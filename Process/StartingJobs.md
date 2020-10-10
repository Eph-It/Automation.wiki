# Starting Jobs

The Worker Processes will contain all the logic to start a job. There will be Manual and Scheduled triggers. Currently, I don't believe there will need to be any others internally, but externally there might be other's visible. For instance, we could surface a "Only start automation when x script returns true" and internally it runs a script every 30 seconds and only continues if it returns true.

# Manual Jobs

Jobs that are started manually will be added by the web service to the Job table with no start time. Workers will query this table every few seconds (if they don't have too many running jobs) and if there's a job with no start time, it will update the start time. To ensure there are no conflicts (multiple workers starting the same job) we'll handle concurrency conflicts the standard [Entity Framework Core way](https://docs.microsoft.com/en-us/ef/core/saving/concurrency) with RowVersion on the Job table.

# Scheduled Jobs

Jobs will be scheduled as CRON jobs internally though we might surface an easier way to handle these. Because CRON cannot be evaluated easily inside of SQL, the schedule will have one row for CRON and one DateTime? column for NextEvaluation. The workers will look at this table for any schedules past the "NextEvaluation" time, calculate the next time it runs, put the next time in the DB (as a concurrency check), then create a Job with no start time which will be picked up by a worker.

