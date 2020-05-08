Denyhosts configuration parameters that expect a unit of time as a value are specified as such:

*number[period]* Where number is an integer greater than zero and period can contain one of the values in *s, m, h, d, w, y*. Where:

-   s: seconds
-   m: minutes
-   h: hours
-   d: days
-   w: weeks
-   y: years

If the period is blank, then seconds is assumed.

Examples:

-   1d is one day
-   10 is 10 seconds
-   10s is 10 seconds
-   3w is 3 weeks
-   30m is 30 minutes
-   120d is 120 days