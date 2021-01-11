# Includes:
**_Time related tools._**

***

# Time converter
## folf::timeTool::daysToHours(const long double*)
Input: (const long double* DAYS)

Return type: long double

Purpose: Converts days to hours.


## folf::timeTool::daysToMinutes(const long double*)
Input: (const long double* DAYS)

Return type: long double

Purpose: Converts days to MINUTES.


## folf::timeTool::daysToSeconds(const long double*)
Input: (const long double* DAYS)

Return type: long double

Purpose: Converts days to seconds.


## folf::timeTool::hoursToDays(const long double*)
Input: (const long double* HOURS)

Return type: long double

Purpose: Converts hours to days.


## folf::timeTool::hoursToMinutes(const long double*)
Input: (const long double* HOURS)

Return type: long double

Purpose: Converts hours to minutes.


## folf::timeTool::hoursToSeconds(const long double*)
Input: (const long double* HOURS)

Return type: long double

Purpose: Converts hours to seconds.


## folf::timeTool::minutesToDays(const long double*)
Input: (const long double* MINUTES)

Return type: long double

Purpose: Converts minutes to days.


## folf::timeTool::minutesToHours(const long double*)
Input: (const long double* MINUTES)

Return type: long double

Purpose: Converts minutes to hours.


## folf::timeTool::minutesToSeconds(const long double*)
Input: (const long double* MINUTES)

Return type: long double

Purpose: Converts minutes to seconds.


## folf::timeTool::minutesToMilliseconds(const long double*)
Input: (const long double* MINUTES)

Return type: long double

Purpose: Converts minutes to milliseconds.


## folf::timeTool::secondsToHours(const long double*)
Input: (const long double* SECONDS)

Return type: long double

Purpose: Converts seconds to hours.


## folf::timeTool::secondsToMinutes(const long double*)
Input: (const long double* SECONDS)

Return type: long double

Purpose: Converts seconds to minutes.


## folf::timeTool::secondsToMilliseconds(const long double*)
Input: (const long double* SECONDS)

Return type: long double

Purpose: Converts seconds to milliseconds.


## folf::timeTool::secondsToMicroseconds(const long double*)
Input: (const long double* SECONDS)

Return type: long double

Purpose: Converts seconds to microseconds.


## folf::timeTool::millisecondsToMinutes(const long double*)
Input: (const long double* MILLISECONDS)

Return type: long double

Purpose: Converts milliseconds to minutes.


## folf::timeTool::millisecondsToSeconds(const long double*)
Input: (const long double* MILLISECONDS)

Return type: long double

Purpose: Converts milliseconds to seconds.


## folf::timeTool::millisecondsToMicroseconds(const long double*)
Input: (const long double* MILLISECONDS)

Return type: long double

Purpose: Converts milliseconds to microseconds.


## folf::timeTool::microsecondsToSeconds(const long double*)
Input: (const long double* MICROSECONDS)

Return type: long double

Purpose: Converts microseconds to seconds.


## folf::timeTool::microsecondsToMicroseconds(const long double*)
Input: (const long double* MICROSECONDS)

Return type: long double

Purpose: Converts microseconds to milliseconds.

***

# Other
## folf::timeTool::sleepFor(long double)
Input: (long double MILLISECONDS)

Return type: none (void)

Purpose: Taking a break for MILLISECONDS milliseconds.


## folf::timeTool::timer::done()
Input: none

Return type: boolean

Purpose: Returns true as soon as the timer is done.

## folf::timeTool::timer::reset()
Input: none

Return type: none (void)

Purpose: Sets the timer's start time to the actual time/restarts the timer.

## folf::timeTool::getTimestamp()
Input: none

Return type: unsigned int

Purpose: Returns the actual time stamp.