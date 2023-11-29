```
/usr/local/Cellar/hbase/2.5.6/bin

/usr/local/Cellar/hbase/2.5.6/libexec/bin
```

## Start using brew
```
brew services list
brew services start hbase
```

## Start
```
% cd $HBASE_HOME
% ./bin/start-hbase.sh
% ./bin/local-master-backup.sh start 2
% ./bin/./local-regionservers.sh start 3
```

## Stop
```
% ./bin/./local-regionservers.sh stop 3
% ls /tmp
% cat /tmp/hbase-<YOUR USER NAME>-2-master.pid|xargs kill -9
% ./bin/stop-hbase.sh
```

## Start regionserver
```
hbase-daemon.sh start regionserver
```

## Config Files
```
/usr/local/Cellar/hbase/2.5.6/libexec/conf

hbase-site.xml
hbase-env.sh
```

