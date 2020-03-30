<details><summary>Comment</summary><u>Comments are throughout this document, clicking on the Comment reveals the comment block.</u></details>

# Hallelulajah
## Introduction
Hallelulajah is a concurrent (non-locking) database residing in-memory with a persistent copy maintained on disk.

Hallelujah was created as a training exercise during a one week professional development period during the COVID-19 pandemic of March, 2020. Hallelujah is written in Java and reimplemented in Python.
Concurrent means multiple clients operate over the same data at the same time without waiting for each other. This concurrency is provided by the standard Java data structure called concurrentSkipList.
A memory resident database means the user actions change memory without using any other input and output devices such as the disk and the network. Memory is used because it has a low latency i.e. users of the database get a fast response.

A persistence database means an ability for the database to rebuild itself after a failure of the host. The database maintains two files on disk: A backup file is all of the add commands needed to re-create the data from the time of the last backup; A journal file is all of the client's actions, and is used to re-do the changes to the data from the time of the last backup.
The most recent changes to the database are volatile. They reside in memory and are lost when the host fails. A client may elect to wait for the volatile changes to become persistent i.e. to be written to disk. The database command is called save (s). It may be used in situations where the client is reading data from a file and has reached the end of the file, the client may want to delay deleting the file until the data, that is associated with the file, is persistent.

## Journalling and backups and persistence changes.

Internal to the database, there is a Server for each user connection to the database. The Server journals to memory. Memory is non-blocking and allows the server to journal immediately without slowing down the database operation. Each Server allocates its own memory so other servers are not journaling to the same memory. Independent memory allows the journaling to be immediate and without waiting for other servers to complete their journaling.

Servers journal in memory using a linkedList data structure. LinkedList.peekLast() and LinkedList.removeLast() are used to access the newer entries at the end of the linkedList. LinkedList.addFirst() is used to add an older item to the beginning of the linkedList.

The journals are ordered by a timestamp of when the change affected the database. The head of the linkedList is the oldest change, the tail is the newest change.
## When are journals written to disk?

Periodically, every 150ms, the journals are read from the Server(s) and written to a journal file that resides on the disk.

Servers use the save command (s) to wait for the recently added data to be persistent. One possible reason for the save command (s), is a Client that reads data from a file. The save command (s) is used at the end of the file, to wait for the database to make all of the changes persistent. Should something go wrong like the host rebooting before the save command returns. In this case, the most recent changes were in volatile memory and they are lost to the reboot. The client did not delete the file it was reading, and the volatile changes are recovered when the same file is processed again by the client.

Journals are written in chronological order. This starts with a timestamp that is the start of writing the journals to disk. This timestamp is passed to each Server. Below is the Server logic to determine which journal to write to disk and which to keep in its memory,
* Events with a timestamp <= (less than and equal) the journaling timestamp, are written to disk.
* Events with a timestamp > journaling timestamp, remain with the Server.

When splitting the journal, the connect (c) command is added to the start of the Server’s journal regardless of retained journals or an otherwise empty journal.

## Ordering the journals to append to the journal file.

Whenever the database has to restart, for example when the host reboots, the journal file allows the database to replay the most recent changes by reading the oldest change from the beginning of the file and the newest change from the end of the file.

The database creates the journal file from the Server’s journals. The standard Java Map data structure is used to order the journals by the timestamps. Multiple changes can occur at the same timestamp, thus the Map is a linkedList of journals.

When combining the journals into a chronological order, the journals from different Servers are interleaved. A journal starts with a connect table (c) and continues with commands that affect that table. As these commands are interleaved, the connect table (c) command needs to be inserted at the start of each subsequence of commands taken from each server’s journal. The merging is accomplished by using the Java Map data structure. The table name is first included in each journal, and the connect (c) command is thrown away and not added to the map. The journals are extracted from the Map in chronological order, and the connect (c) command is added to the backup file but only when needed.

## How to backup the database, how are new changes ignored?

A backup is to take a copy of the values stored in the database for a particular point in time, while ignoring changes that occur while the backup process is ongoing.
<details><summary>Comment</summary><p><u>Currently, the backup and journaling are both every 150ms; only when there are journals does this occur but the backup too occurs every 150ms. The backup needs to occur less frequently, and need to be a configurable time period but not a time of day; TOD assumes off hour backups when the database is less busy, but this database is designed to be busy all the time 24/7 and backups to be part of the normal processing.</u></p></details>

### What is wrong with directly copying the database to disk?

When thinking about how to backup the database, one immediate thought is to pause the database, to prevent changes, and walk through the database, copying the data to disk. Let’s look at the two problems with this strategy.

Pausing the database will stop the clients who have to wait for the backups to complete. But, clients cannot wait. Clients must be able to concurrently change the database at any time including during the backups.

Taking a copy of the data requires additional memory to hold a copy of the keys to the data. Depending on the size of the tables particularly the number of keys, a large amount of memory is needed by ConcurrentSkipListMap.iterator to create a Set of keys. Being an in-memory database means a large amount of memory is not available for backup.

### How is the database backed up?

Rather than pause the database and copy the data, instead, the backup is created by extracting the keys one by one from the past backup and journal file.

The backup process starts by writing the volatile changes to the journal file, the changes up to the backup start time.

Backup reads one key at a time from the backup file and then the journal file. The backup and journal files are for a prior version of the database, and a key taken from these files may not exist in the current version of the database i.e. if that row was deleted. The backup process must check each key by querying the database, the logic is below:
* A non-null value from Hall.tables is the backup value.

The above logic is incomplete, it does not consider changes that can occur while the backup is in progress. The backup process wants the version of the data that was available at the time of starting the backup. This is accomplished by the servers. They use another concurrentSkipList, called deleted_table, to hold data that is changed during the backup process.

The deleted_table is used by the server in the follow way,
1. Hall.backup = true1.
   1. Deleting row:
      1. Move row from hall.table to hall.deleted_Table if not already present.
   2. Adding row:
      1. Add key=>null if not already present in hall.deleted_Table.
   3. Replace row:
      1. Add key=>old value if not already present in hall.deleted_Table
   4. Add Table
      1. If tablename not already in deleted_table, add tablename to deleted_table with a null table to indicate it’s not to be backed up.
   5. Delete table
      1. Add table to deleted_table
2. Regardless of the backup or not, the client procedure is the same,
   1. Deleting row:
      1. Delete row from hall.table
   2. Adding row:
      1. Add row to hall.table
   3. Replace row:
      1. Replace row in hall.table
   4. Add table:
      1. Add table to hall

The above incomplete backup logic is completed by the following two steps (steps 1 and 3). They query the deleted_table. Note that step 3 is needed for the case when, in between step 1 and 2, a client both adds the original value to Hall.deleted_table and also delete from Hall.tables. In this case, the query in step 1 did not see the insert into deleted_tables, and the query in step 2 did not see the data in hall.tables. A second query of deleted_tables finds the deleted value.
1. Query Hall.deleted_Tables,
   1. A non-null value from Hall.deleted_tables is the original value - backup this key-value pair; 
   2. A null value from Hall.deleted_tables is a value added since the backup started - do not backup this key-value pair.
2. A non-null value from Hall.tables is the original value - backup this value
   1. unless step 3 returns a value then backup that value instead;
3. Query Hall.deleted_Tables again,
   1. A non-null value from Hall.deleted_tables is the original value - backup this key-value pair;
   2. A null value from Hall.deleted_tables is a value added since the backup started - do not backup this key-value pair.

## What is in the backup file?

The backup is a file of database commands. The commands are of the type connect-table (c) and replace-row (r). Except, connect-table will create the table if it does not exist, and replace-row will create the row if it does not exist.

# Command Line Interface

The CLI is synchronous except the repeat mode, it is asynchronous. Synchronous has the CLI wait for the response before the user can send another request. The repeat mode sends the next command before the response is received for the previous requests. 

The CLI has a machine mode (M) and a human mode (H), the human mode sends verbose responses and error messages, the machine mode only replies to queries and then only when the query response has a value to display.

# What are all of the database commands?

Lexically, the commands are a single character and any parameters are comma separated. A comma in the key is escaped using a backslash, but no escaping is needed in the data.
<details><summary>Comment</summary><p><u>Escape is not implemented!</u></p></details>

| Command | Description | Prerequisites |
| - | - | - |
| `c,<table name>` | connect to table | table must already exist |
| `+,<table name>` | add table | Connects without error when the table already exists |
| `-` | Remove table | Table must be connected |
| `a,<key>,<data>`<br>i.e. `a,1,one,une,uno` | add row | Note: no escape in the data |
| `d,<key>`<br>I.e. `d,1` | deletes row and returns row data | |
| `q,<key>`<br>I.e. `q,1 one,une,uno` | return row data | |
| `r,<key>,<data>`<br>I.e. `r,1,one` | Replace a row | |
| `s` | Waits until all volatile changes for this client have been made persistent | |
| `H` | Human response from the database i.e. error messages and confirmations | |
| `M` | Machine response from the database i.e. no confirmations and no error messages | |

The above prerequisite of “Table must be connected” means the command itself does not identify the table it is affecting. The table name was prior identified by an add table (+) or a connect table (c) command. For example, in step 2 (in the examples below) the table called “test” is deleted without specifying the table name, the table was prior identified in step 1 by the add table (+) command. Another example, in step 3 fails to add data because a table was deleted at step 2 and the Server is not connected to a table.

Example commands with the human (H) responses,
<pre>
0>H
Hallelulajah
1>+,test
Success : created or connected to test
2>-
Success : table test deleted
3>a,1,one
Fail : please connect (c) to a table
4>+,test
Success : created or connected to test
5>a,1,one
Success : row added
6>q,1
one
7>r,1,two
Success : replace row at 1
8>q,1
two
9>d,1
Success : deleted row at 1
10>q,1
Fail : no such row
11>-
Success : table test deleted
</pre>

The same commands are shown below but with the machine (M) response. A rigid conformity to the database language is expected when a machine connects to the database. In this case the human response is an unwanted overhead.

There are no acknowledgements in the Machine responses.
<pre>
0>M
1>+,test
2>-
3>a,1,one
4>+,test
5>a,1,one
6>q,1
one
7>r,1,two
8>q,1
two
9>d,1
10>q,1
11>-
</pre>

# Bulk processing using the Command File Interface.
<details><summary>Comment</summary><p>CFI is not implemented!</p></details>

The Command File Interface (CFI) uses multiple connections to the database to provide faster loading. The commands are not performed in the order found in the file. Multiple blocks of commands are read from the file, each block is processed sequentially over a different connection to the database. This is why the requests are not processed in the order they appear in the file, and if ordering is important then CFI is not to be used.

The CFI also has the same asynchronous communication of the machine mode in the CLI, the next request is sent without waiting for the response to previous requests.

# Spawning of databases to process more or less data.
<details><summary>Comment</summary><p><u>Spawning databases and the Controller are not implemented!</u></p></details>

## Addressing overload by spawning of databases to expand the cluster.

A database is overloaded when it is at capacity; the memory is at more than 90% used, or the cpu(s) is at more than 90% busy.

The overloaded database makes a request to a controller. The controller then redeploys the data across three new databases. The data is split evenly across two new databases. The third database is the distributing database, and is set up to redirect requests to the other two databases.

The distributing database uses partial keys. The strategy for the partial keys is dependent on analysis of the keys in the overloaded database. A multitude of strategies are tried, the best strategy is deployed. Highest bytes is the simplest strategy, for example, with the keys (“hello world”, “heavy world”) a query with a key starting with “hell” are directed to database(a) and a query with a key starting with “heav” are directed to database(b).

## Addressing underload by spawning of databases to shrink the cluster.

A database is underloaded when the memory is at less than 10%, or the cpu(s) is less than 10%.

The underloaded database makes a request to a controller. The cluster can be shrunk when the underloaded database is one of the pair of destination databases in a subcluster. The controller creates a new database to replace the subcluster. The data is combined out of the pair of databases, and put into the new database. The subcluster is removed by decommissioning the distribution database and the two destination databases; replaced by the one new database.

# Ingesting different data formats.

<details><summary>Comment</summary><p><u>Ingests are not implemented!<br>Expand this section, build the ingest engine for text and XML and JSON and protobuf file formats.</u></p></details>

Use the StartElement and EndElement structure to discover the data values. Have a mapping of fields to table Add examples.

# Analytics across the cluster.
<details><summary>Comment</summary><p><u>Analytics are not implemented!</u></p></details>

Analytics are follow-on queries that join data from different tables to create a flat data structure that has all the data in the one table.

For example, here is an analytic that enriches Truck’s GPS coordinates with the City and Country, and creates the truckGPSCityCountry database.
<pre>
c,truckGPS
t,<trunk_id>,<utc>,<gps_lan>,<gps-lon>
c,GPSCityCountry
q,<gps-lat>,<gps-lon>
<city>,<country>
c,truckGPSCityCountry
a,<trunk_id>,<utc>,<gps-lat>,<gps-lon>,<city>,<country>
</pre>

The analytic is distributed across the cluster in the following way.

<pre>
c,truckGPS
t,123456789,2020-03-20T22:31:23,45.424721,-75.695000
c,GPSCityCountry
q,45.424721,-75.695000
Ottawa,Canada
c,truckGPSCityCountry
a,123456789,2020-03-20T22:31:23,45.424721,-75.695000,Ottawa,Canada
</pre>

The transit command (t) means the data is passed through this database on its way to be stored in other databases; the tuckGPS database temporarily holds data, this is until the query on the GPSCityCountry table has completed, and then the data is pushed off to the truckGPSCityCountry database.

The analytics introduce nested conditions of: and ([ to ]), or (( to )); subcommands of is_equal (=) and is_not_equal (!).

The analytics introduce spawning (s). A query can spawn itself as many times as it likes. Spawns run in parallel.

For example,
<pre>
c,truckGPSCityCountry
t,<trunk_id>,<utc>,<gps-lat>,<gps-lon>,<city>,<country>
[
(
=,<country>,Canada
=,<city>,Ottawa
]
[
=,<country>,Canada
=,<city>,Montreal
]
)
</pre>