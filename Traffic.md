## Notes
### Amazon Builder's Library - Using Load Shedding to Avoid Overload
* Seeking to determine the "ideal" number of concurrent connections a server should accept.
* Found that "maximum connections" was too imprecise.

* As a server reaches high utilization; latency increases. [Universal Scalability Law, Amdahl's law]

* Throughput - rps sent to a server
* Goodput - rps of requests that are successful and low enough latency for a client to accept

* Problems with overload
    * Positive feedback loop - client error -> wasted work, client retries

Solutions: Load Shedding
* Only accept requests where latency can be low enough to reply before client timeout.
* Maintain goodput even when throughput exceeds limits.
* Even with load shedding, goodput will eventually fail [good chart].

Testing
* If you don't test to the breaking point and far beyond; assume least desirable failure
* Ideal result is for goodput to plateau when close to full utilization and remain flat with increasing throughput
* Critical to measure client-perceived availability and latency
* Critical to test overload before exploring mechanisms to avoid it
* Each mechanism introduces complexity

Testing Techniques
* Fixed fleet, gradually increasing load
* Sustained, fixed load while removing fleet capacity

Watch Outs
* Do not pollute metrics with failed request latencies.
* Take care with how load shedding interacts with autoscaling.

Load Shedding Mechanisms
* Prioritizing Requests - health checks are critical
* Watch the clock - provide timeout hints to upstreams
* Perform bounded work to avoid wasting work
* Watch out for queues - importance cannot be overstated
* Protect in lower layers - set max_conns high and implement more accurate load shedding at lower layers
* Protect in layers - want some layer to take on the request and log it before dropping
