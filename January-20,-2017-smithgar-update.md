# Progress
Matthew and Cody have been setting up Ciao using the automated deploy docker image. They have had a few issues with the set up, but they are making progress.

I have been working on Ruby scripts to parse the output from iperf and qperf into CSV format so it is easier to work with. iperf was pretty simple to set up because it has an option to output its data in JSON format which is easy to parse. qperf does not have a computer friendly output option so the script for parsing its output is more complex. I am familiar with Ruby and it has strong native support for string manipulation so I chose it for this task.

# Issues
We are having a cert issue with setting up Ciao that Cody and Matthew are working on.

# Next Steps
* Get the automated deploy working for Ciao.
* Finish up the script that parses the qperf output into a CSV.