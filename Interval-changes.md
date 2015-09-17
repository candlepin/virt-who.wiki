# Virt-who interval and change detection #

## Document Purpose ##
There have been a number of changes to the interval at which virt-who sends its mappings.
This page seeks to describe and explain these changes.

## Change Detection ##
Virt-who now sends reports only if there have been changes in the content of the report.
We determine which previous report to compare to based on the source of the report.
Ex. A new report coming from config_a is compared to the last report sent successfully from config_a

### How this affects the interval ###
If we have configured virt-who to send a mapping every minute, previously we would have seen one report a minute (excluding any network latency in retrieving the report). Now that we are checking for changes, in the report we should not expect to see a report be sent every minute unless there are changes happening in between this interval.

## Explicit Rate Limiting ##
Now in virt-who the interval value (the one set like so `virt-who -i 60`) is used both to determine how quickly to poll the configured hypervisors/host servers but also how quickly to attempt to send a mapping from a **single** configured host server. There is now a built-in disconnect between when reports/mappings are gathered and when they are sent. New reports are stored and sent (in the order they arrived) one at a time on the interval. This is to avoid exceeding the rate limit allowed by the server.

Should we receive a newer report/mapping from a particular configuration or source before the last one has been sent, the newer report takes the place of the now stale one. The expectation here is that the latest report/mapping from a given configuration is the one we care about.

Should the rate limit be exceeded (as noted by receiving a http code 429 response from the server) virt-who will set the next time to send a mapping further into the future. The following is what is done when a 429 is received when sending a report. 
>`# We've exceeded the rate limit`  
`self._429_count += 1`  
`retry_after = getattr(e, 'headers', {}).get('Retry-After') \`  
`or RetryAfter`  
`self.queue_timeout = (retry_after ** self._429_count)`

Should any network or restlib error occur while sending the report/mapping for a particular configuration, that configuration is retried after trying any other configurations that are waiting.

### How Explicit Rate Limiting affects the interval ###
The sort of round robin trial and error here means that there will be a different sort of delay involved in getting updates server side. The amount of time necessary (in theory excluding network latency and assuming no network or restlib errors/exceptions) should be `interval*number_of_configurations`

The impact of obeying the 429s received from the server should be minimal as the default interval (and minimum interval) has been set to one minute (60 seconds) to ensure reports/mappings are sent slower than the minimum rate.
