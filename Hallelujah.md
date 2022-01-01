<details><summary>Comment</summary><u>Comments are throughout this document, clicking on the Comment reveals the comment block.</u></details>

# Hallelujah
## Introduction
Hallelujah is a concurrent (non-locking) database residing in-memory with a persistent copy maintained on disk.

Hallelujah was created as a training exercise during a one week professional development period during the COVID-19 pandemic of March, 2020. Hallelujah is being rewritten into Python.

Concurrent means multiple clients operate over the same data at the same time without waiting for each other.

A memory resident database means the user actions change memory without using any other input and output devices such as the disk and the network. Memory is used because it has a low latency i.e. users of the database get a fast response.

A persistence database means an ability for the database to rebuild itself after a failure of the host. The database maintains two files on disk: A backup file is all of the add commands needed to re-create the data from the time of the last backup; A journal file is all of the client's actions, and is used to re-do the changes to the data from the time of the last backup.

The most recent changes to the database are volatile. They reside in memory and are lost when the host fails. A client may elect to wait for the volatile changes to become persistent i.e. to be written to disk. The database command is called save (s). It may be used in situations where the client is reading data from a file and has reached the end of the file, the client may want to delay deleting the file until the data, that is associated with the file, is persistent.

## Journalling and backups and persistence changes.

**No persistence (journaling and backups) in the python implementation, probably will include persistence, and at that time the following discussion will be relevant again.**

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

The journaling is written to disk every 150ms; only when there are journals does this occur.

The backups occur less frequently, and are a configurable time period but not a time of day; TOD assumes off hour backups, when the database is less busy but this database is designed to be busy all the time; and backups to be part of the normal processing.

### What is wrong with directly copying the database to disk?

When thinking about how to backup the database, one immediate thought is to pause the database, to prevent changes, and walk through the database, copying the data to disk. Let’s look at the two problems with this strategy.

Pausing the database will stop the clients who have to wait for the backups to complete. But, clients cannot wait. Clients must be able to concurrently change the database at any time including during the backups.

Taking a copy of the data requires additional memory to hold a copy of the keys to the data. Depending on the size of the tables particularly the number of keys, a large amount of memory is needed to create a Set of keys. Being an in-memory database means a large amount of memory is not available for backup.

### How is the database backed up?

Rather than pause the database and copy the data, instead, the backup is created by extracting the keys one by one from the past backup and journal file.

The backup process starts by writing the volatile changes to the journal file, the changes up to the backup start time.

Backup reads one key at a time from the backup file and then the journal file. The backup and journal files are for a prior version of the database, and a key taken from these files may not exist in the current version of the database i.e. if that row was deleted. The backup process must check each key by querying the database, the logic is below:
* A non-null value from Hall.tables is the backup value.

The above logic is incomplete, it does not consider changes that can occur while the backup is in progress. The backup process wants the version of the data that was available at the time of starting the backup. This is accomplished by the servers.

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