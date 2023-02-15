There is a simple Launch Agent included with MOSBasic to make the data dumps run every day at 7:01am.  LaunchAgent goes in your personal folder as ROOT shouldn't be needed to run any of this after its been setup.  Commands to set it up:


    mkdir ~/Library/LaunchAgents;\
    cd ~/Library/LaunchAgents;\
    ln -s /Users/Shared/MOSBasic/LaunchAgents/com.smillieware.MOSBasicDailyDump.plist .\
    launchctl load -w ~/Library/LaunchAgents/com.smillieware.MOSBasicDailyDump.plist

This way you always have a decent cache of data on hand for less lookups during the work day.