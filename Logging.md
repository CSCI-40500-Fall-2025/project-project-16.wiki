1)
Our project logging strategy was to log our codebase from end to end. We mostly wanted to log the latency of our program. This involves us using the time library to calculate the time it takes for the program to compile and get the data from the API. This is due to us using an API that's open source and has no OAuth or API Key affiliation.  

2)
The logging framework that's being used is the Python Logging framework. This framework is built in, and it handles all the logging. Previously, before we had the logging console, we used an app.log to stash our log commits.  

3)
The logging console we are using is BetterStack; this was previously known as Logtail. This service is great, and we are using their library in order to easily access and connect our logs. This service has an "app & trace" section where we get all our logs in real time. When we first made the logging logic, we didn't store the logs anywhere, just displaying them on the console. Integrating this library was very seamless and only required a few lines of code in the logger.py, which is the configuration file. (Password on BrightSpace) 

Screenshot of BetterStack:
<img width="1843" height="882" alt="image" src="https://github.com/user-attachments/assets/99bcceb8-c2cc-4cfe-9b60-75baf5eee0da" />

4)
Recent CI (Wasn't able to get permalink for some reason): https://github.com/CSCI-40500-Fall-2025/project-project-16/actions/runs/19524606538/job/55894886547 (server/test_logging.py::test_logging PASSED                              [100%])

5) 
https://github.com/CSCI-40500-Fall-2025/project-project-16/blob/df1bb07cdade20504721e0248285d3d788c422bc/server/app.py 
-> This file contains: 
INFO: logger.info(f"Request received: GET /artists/random (count={count})")
DEBUG: logger.debug(f"Created new artist ID={new_artist.id}")
WARNING: logger.warning("Invalid vote payload received")
ERROR: logger.error(f"Error in /artists/random: {e}", exc_info=True)  

6) For password to BetterStack  CHECK BRIGHTSPACE,  IT ALSO CONTAINS THE URL LINK!

