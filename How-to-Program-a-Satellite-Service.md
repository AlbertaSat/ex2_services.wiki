## What is a Service?

A service is a user-accessible suite of functionality, logically separated into "business actions" - for our purposes, each service generally maps to a connected device, or set of telemetery. [Wikipedia SOA](https://en.wikipedia.org/wiki/Service-oriented_architecture)

[Here's](https://pdfs.semanticscholar.org/f2c6/8bc98a02dcd0d9d6f2e0c11c66d53e53d169.pdf) some other reading on cubeSat software architecture that supplies good context.

#### Note about the design
Some things are in the platform/ folder to separate the generic service functionality and network management from the platform implementation. We are only implementing services on the Athena OBC on Ex-Alta 2; we will continue to keep things separate for future reuse.

The ground station component is also covered here.

#### Note about buffer management!!
Please pay close attention to the details about when, and where buffers should be free'd. There is a strict pattern for this.

## At a glance, the steps for adding a new service are:
1. Establish which CSP port will be used for your service. Add it to the `services.h` file. Here you will also add an enumeration for the sub services offered by your service. For example, the `time management` service uses `port 9` and has two subservices on the given sub ports.
```
#define TC_TIME_MANAGEMENT_SERVICE 9
typedef enum { SET_TIME = 0, GET_TIME = 1 } Time_Management_Subtype;
```
2. Add a queue for your service in the `platform/obc.c` file's `start_service_handlers.c` file which will be called on startup. This will be used to put network requests in a queue to be services when the CPU has time. For example, the `time management` queue looks like this:
```
if (!(service_queues.time_management_app_queue =
            xQueueCreate((unsigned portBASE_TYPE)SERVICE_QUEUE_LEN,
                         (unsigned portBASE_TYPE)CSP_PKT_QUEUE_SIZE))) {
    ex2_log("FAILED TO CREATE time_management_app_queue\n");
    return SATR_ERROR;
  };
```
The queues are kept in a struct, defined in `platform/obc.h`
```
typedef struct {
  xQueueHandle response_queue,  // Each platform must define a response queue
      hk_app_queue, time_management_app_queue;
} Service_Queues_t;
```
You can usually use the existing values for queue length and size.

3. Add a service dispatch task in `platform/obc.c` file's `start_service_handlers.c`. This will receive network requests from the queue and call the service handler with the incoming data. The `time management` dispatch task looks like:

```
  if (xTaskCreate((TaskFunction_t)time_management_app_route,
                  "time_management_app_route", 300, NULL, NORMAL_SERVICE_PRIO,
                  NULL) != pdPASS) {
    ex2_log("FAILED TO CREATE TASK time_management_app_route\n");
    return SATR_ERROR;
  }
```
And the implementation in the same file is the following:
```
static void time_management_app_route(void *parameters) {
  csp_packet_t *packet;
  for (;;) {
    if (xQueueReceive(service_queues.time_management_app_queue, &packet,
                      NORMAL_TICKS_TO_WAIT) == pdPASS) {
      if (time_management_app(packet) != SATR_OK) {
        csp_buffer_free(packet);
      }
    }
  }
  return;
}
```
#### Buffer Note: if the service handler, `time_management_app()` fails, it is the job of this task to free the packet. The service handler should never free the packet

4. Add the service handler. This is where the actual implementation of the service lives. There are several things that should be the same for any service.
* The sub service command is in byte 0 of the CSP packet. Meaning it should be retrieved like so (where SUBSERVICE_BYTE == 0):
```
uint8_t ser_subtype = (uint8_t)packet->data[SUBSERVICE_BYTE];
```
* Any data extracted from the incoming packet should be *converted to the proper data type, and converted to host byte order*. For example, in the `time_management` service, we have to convert the uint8 to uint32, and convert to host byte order before using the data, like so:
```
cnv8_32(&packet->data[IN_DATA_BYTE], &temp_time.unix_timestamp); // Convert uint8 -> uint32 (see service_utils.c for more functions)
temp_time.unix_timestamp = csp_ntoh32(temp_time.unix_timestamp); // Convert to host byte order for 32 bit int (see csp/csp_endian.c for more functions)
```
* The response should leave the sub service command byte as-is, and should place any error code in the next byte (byte 1). Even if there is no payload data, an error/status code should be returned. For example, the time management service, when asked to `get_time` will load the status byte, and then the output data bytes like so:
```
      HAL_sys_getTime(&temp_time.unix_timestamp);
      temp_time.unix_timestamp = csp_hton32(temp_time.unix_timestamp); // Convert back to network order!!!
      status = 0;
      memcpy(&packet->data[STATUS_BYTE], &status, sizeof(int8_t)); // 0 for success
      memcpy(&packet->data[OUT_DATA_BYTE], &temp_time.unix_timestamp, sizeof(uint32_t));
```
* Finally, set the packet length, and add the the response queue. This is done like so:
```
      set_packet_length(packet, sizeof(int8_t) + sizeof(uint32_t) + 1); // Subservice + status + data
      // Step 5: return packet
      if (queue_response(packet) != SATR_OK) {
        return SATR_ERROR;
      }
```
#### Buffer Note: the response queue will take care of freeing the packet unless there is an error adding to the queue, in which case we should return an error and let the dispatcher free the buffer.

## Service handler with complex return data
More complex return data can be handled in a similar way. We will use the housekeeping service as an example. When a packet requesting housekeeping data arrives, the `parameter_report` function is called, which defers the actual data collection to the `Platform/hal/obc_hal.h` file to maintain the separation of platform-specific code from the service implementation. The service handler code looks like:
```
  size_t size = HAL_hk_report(packet->data[SID_byte], packet->data + SID_byte + 1);

  set_packet_length(packet, size + 2); // plus one for sub-service + SID

  if (queue_response(packet) != SATR_OK) {
    return SATR_ERROR;
  }

  return SATR_OK;
```
Which is similar to what is discussed above, except where we pass the the HAL (hardware abstraction layer) code, the pointer to where we want the data to be put into our packet. The `HAL_hk_report` might then implemented like so (for the case where we have requested temperature data):
```
typedef struct __attribute__((packed)) {
  float temperature1;
  float temperature2;
} HK_temperature;

size_t HAL_hk_report(uint8_t sid, void *output) {
        if (sizeof(HK_temperature) > csp_buffer_data_size() - 2) {
            return 0;
        };
        /*Get packet from temp queue*/
        HK_temperature *temp = (HK_temperature *)output;
        temp->temperature1 = csp_htonflt(HAL_get_temp_data1());
        temp->temperature1 = csp_htonflt(HAL_get_temp_data2());
      return sizeof(HK_temperature);
}
```
Notes:
* The packet data is cast to a void pointer (void*) and then is cast to the structure we want to return to the ground
* The structure uses the directive `__attribute__((packed))` which pushed the data fields together and gets rid of padding, which we want for this purpose
* The byte order is converted to network order (`htonflt`)
* We check that the size of the structure is not larger than the CSP buffer size

This packet has now been modified by the HAL function, and can then be treated like the other case (set packet size, set status byte, and return!)
