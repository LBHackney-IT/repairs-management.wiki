## Diagnostics

## Tools
* https://dashboard.heroku.com/apps/hackney-repairs-production/metrics/web
* https://appsignal.com/unboxed-hackney-repairs/sites/5b994114ebad646bbcade0a5/dashboard
* https://hackney-repairs-production.herokuapp.com/delayed_job
* Swagger/Cloudwatch for the API

## Components of Rails app (a.k.a. the "Front End")

* Web dynos
* Redis - caches responses from the API
* Postgres - contains the delayed job queue
* Neo4j - records what work orders and related to each other and the last Work-order/note that was imported
* Heroku Scheduler - kicks off feed worker jobs every 5 minutes
* Feed Worker - accesses the feed api to keep the Neo4j DB up to date - there must be only 1 feed worker
* Worker - runs non-feed related jobs

## What normal looks like
* Background jobs are kicked off every 5 minutes
* Web requests can take around 15s to load when the downstream system is busy
* Some requests may take over 20s if very busy - this can happen when we are trying to request appointment
  data from a system known as DRS. Pages are:
  * Api::WorkOrdersController#notes_and_appointments
  * Api::WorkOrdersController#description

## Things that can be done

* Verify the API is running
  * via swagger
  * via the rails console:
    ```
    > Hackney::WorkOrder.find '01902630'
    => #<Hackney::WorkOrder:0x000055cf9472fd08 @reference="01902630", @rq_ref="03529606",
       @prop_ref="00034545", @created=Thu, 02 Aug 2018 14:26:21 +0000, @date_due=Fri ...
    ```

* Restart the dynos
  * can be done at any time, the workers should be able to handle a restart without any data loss

* Restore Neo4j
  * shut down the workers (scale the feed-worker & worker dynos to zero)
  * restore to a last known good backup
    * [Heroku Dashboard](https://dashboard.heroku.com/apps/hackney-repairs-production) > GrapheneDB > Backups
  * destroy all the existing jobs via the delayed_job web console
  * restart the workers
  * the feed system will catch up

* Restoring postgres
  * postgres only contains the delayed job queue - restoring an old backup might cause the feed to lose some 
    citations. However, you could follow the restore neo4j process and restore postgres before destroying all
    the jobs.

* Stopping background tasks from being created
  * Edit the heroku scheduler config, but `echo ` in front of each of the commands
