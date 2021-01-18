Welcome to the SQLBudgeter-HDB wiki!

DESCRIPTION: This tool is used for monitoring expensive SQLs of SAP systems running on a HANA DB.

Features: --->
* 01: SQLBudgeter-HDB will be monitoring expensive SQLs of last 2 days
* 02: It will generate a report of the expensive SQLs and send it out to the following peopele -
* 02: sudhanshu.shekhar@company.com, YourMailingList@company.com


Below is the right way to execute the SQLBudgeter-HDB tool: --->
* Please execute me as the sidadm user only.
*  Adhoc execution --> ./SQLBudgeter-HDB.sh SID USERSTORE_KEY
*  Cron execution -->
 Script to generate the report for the expensive SQL statements in HDB, Runs every Monday @ 02:00 AM Server Time
 * 00 02 * * 1 /home/sidadm/SQLBudgeter-HDB.sh SID USERSTORE_KEY > /dev/null 2>&1