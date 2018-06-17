1. Disable the log shipping jobs on both servers.
2. Back up the database on Server A.
3. Restore the database with the backup you just created and with norecovery on Server B.
4. Re-enable the log shipping jobs on both servers.

NOTE: To get DB to standby mode:

RESTORE DATABASE name_of_db WITH STANDBY=N'C:\tmp\TestRestore_RollbackUndoFile.tuf'

