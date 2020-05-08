Denyhosts configuration parameters that expect a unit of time as a value are specified as such:
_number[period]_ Where number is an integer greater than zero and period can contain one of the values in _s, m, h, d, w, y_. Where:

* s: seconds
* m: minutes
* h: hours
* d: days
* w: weeks
* y: years
If the period is blank, then seconds is assumed.

Examples:

* 1d # one day
* 10 # 10 seconds
* 10s # 10 seconds
* 3w # 3 weeks
* 30m # 30 minutes
* 120d # 120 days