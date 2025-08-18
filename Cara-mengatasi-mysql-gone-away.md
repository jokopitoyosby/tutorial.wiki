```
jokopitoyo@crystal:~$ sudo grep -B 20 -A 5 "2025-08-18.07:21" /var/log/mysql/error.log
jokopitoyo@crystal:~$ sudo grep "2025-08-18.Error\|2025-08-18.*ERROR" /var/log/mysql/error.log
2025-08-18T00:21:13.406237Z 988254 [ERROR] InnoDB: Trying to access page number 105052 in space 37, space name shvtracker/tracks_report_2025_08_03, which is outside the tablespace bounds. Byte offset 0, len 16384, i/o type read. If you get this error at mysqld startup, please check that your my.cnf matches the ibdata files that you have in the MySQL server.
2025-08-18T00:21:13.406269Z 988254 [ERROR] InnoDB: Server exits.


InnoDB: Trying to access page number 105052 in space 37, 
space name shvtracker/tracks_report_2025_08_03, 
which is outside the tablespace bounds

Ini adalah corruption pada file tablespace - InnoDB mencoba mengakses halaman yang tidak ada.


update 

[mysqld]
innodb_force_recovery = 1


Level recovery:

1 - Mengabaikan corrupt pages
2 - Mencegah master thread berjalan
3 - Tidak rollback transaksi
4 - Mencegah insert buffer merge
5 - Tidak melihat undo logs
6 - Tidak redo log recovery

sudo systemctl restart mysql
``