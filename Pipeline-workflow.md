# A standalone notebook DLC
## Dev
How to debug
## Test
Run single op with inputs 

Then we chose only one op the inputs field became available in a config.

![notebook_s8e_launchpad](https://user-images.githubusercontent.com/1010096/221919081-46c2e2b2-eaa9-47cd-bd28-480a18592dd0.png)

## Execute a pipeline
Execute a pipeline from a command line and watch the process status in Dagit.   
```bash
dagster job execute -f dag.py
```