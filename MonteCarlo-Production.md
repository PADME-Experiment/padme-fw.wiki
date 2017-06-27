N.B. The MC production package is under development and does not work yet.
## How to use the MonteCarlo production package

Log on the production machine (to be defined) with the production account (to be defined).

Go to the top production directory

`> cd MCProd`

Choose a name for your production. This name must be unique, cannot contain blanks, and should give some "human readable" information on its content (better recommendations to be added). E.g. mceplus550MeV_000

Create the macro file to be used for the production. The file should be named <name_of_the_production>.cfg and placed in the "cfg" subdirectory of MCProd. E.g. cfg/mceplus550MeV_000.cfg

Decide how many jobs you want to launch and what site to use. Currently two sites are available: LNF(default) and CNAF.

Start the production:

`> PadmeMCProd -n <production_name> -j <number_of_jobs> -s <site>`

 e.g. to launch 100 jobs on the CNAF site:

`> PadmeMCProd -n mceplus550MeV_000 -j 100 -s CNAF`

The production script will then:

* ask the user for the certificate password (to be defined) to create a long-lived passwordless proxy to be used by the jobs
* create a directory named prod/<production_name>: this directory will contain a set of job directories, one per submitted job, where all the job-related information will be stored.
* create a directory named mcprod/<production_name> in the PADME area of the CNAF tape library: all output from the jobs will be automatically copied here
* create the production in the MCProdDB database at LNF
* submit all the jobs to the CE of the selected site (and register them on the MCProdDB database)
* start polling the jobs every 5 mins waiting for them to end
* when a job ends, collect job stdout and stderr files and update job entry in DB with final information (job duration, events produced, errors, ...)
* when all jobs have ended, save final production information in the database and exit

The current version of the production manager requires a terminal to be connected all the time. In the final version the production manager will "demonize" itself after initializing the jobs.