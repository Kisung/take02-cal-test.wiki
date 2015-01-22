Welcome to the take02-cal-test wiki!

일반 텍스트로 디렉토리 구조 붙여넣기
-----------------------
drwxr-xr-x 11 ubuntu ubuntu    4096 Jan 21 07:07 ./
drwxrwxr-x  3 ubuntu ubuntu    4096 Jan 21 07:07 ../
drwxr-xr-x  3 ubuntu ubuntu    4096 Nov  8 17:00 bin/
-rw-r--r--  1 ubuntu ubuntu  384641 Nov  8 17:00 CHANGES.txt
drwxr-xr-x  2 ubuntu ubuntu    4096 Nov  8 17:00 conf/
drwxr-xr-x 22 ubuntu ubuntu    4096 Nov  8 17:01 docs/
-rw-r--r--  1 ubuntu ubuntu 5493587 Nov  8 17:00 hbase-0.94.25.jar
-rw-r--r--  1 ubuntu ubuntu 2787708 Nov  8 17:00 hbase-0.94.25-tests.jar
drwxr-xr-x  7 ubuntu ubuntu    4096 Nov  8 17:00 hbase-webapps/
drwxr-xr-x  4 ubuntu ubuntu    4096 Nov  8 17:01 lib/
-rw-r--r--  1 ubuntu ubuntu   11358 Nov  8 17:00 LICENSE.txt
drwxrwxr-x  2 ubuntu ubuntu    4096 Jan 22 00:02 logs/
-rw-r--r--  1 ubuntu ubuntu     897 Nov  8 17:00 NOTICE.txt
-rw-r--r--  1 ubuntu ubuntu   96101 Nov  8 17:00 pom.xml
-rw-r--r--  1 ubuntu ubuntu    1358 Nov  8 17:00 README.txt
drwxr-xr-x  2 ubuntu ubuntu    4096 Nov  8 17:01 sbin/
drwxr-xr-x  3 ubuntu ubuntu    4096 Nov  8 17:00 security/
drwxr-xr-x  9 ubuntu ubuntu    4096 Nov  8 17:00 src/
ubuntu@ip-10-0-0-137:~/pinpoint/quickstart/hbase/hbase-0.94.25$ cd logs/
ubuntu@ip-10-0-0-137:~/pinpoint/quickstart/hbase/hbase-0.94.25/logs$ ll

-------------------


마크다운 코드블럭 적용

```bash
drwxr-xr-x 11 ubuntu ubuntu    4096 Jan 21 07:07 ./
drwxrwxr-x  3 ubuntu ubuntu    4096 Jan 21 07:07 ../
drwxr-xr-x  3 ubuntu ubuntu    4096 Nov  8 17:00 bin/
-rw-r--r--  1 ubuntu ubuntu  384641 Nov  8 17:00 CHANGES.txt
drwxr-xr-x  2 ubuntu ubuntu    4096 Nov  8 17:00 conf/
drwxr-xr-x 22 ubuntu ubuntu    4096 Nov  8 17:01 docs/
-rw-r--r--  1 ubuntu ubuntu 5493587 Nov  8 17:00 hbase-0.94.25.jar
-rw-r--r--  1 ubuntu ubuntu 2787708 Nov  8 17:00 hbase-0.94.25-tests.jar
drwxr-xr-x  7 ubuntu ubuntu    4096 Nov  8 17:00 hbase-webapps/
drwxr-xr-x  4 ubuntu ubuntu    4096 Nov  8 17:01 lib/
-rw-r--r--  1 ubuntu ubuntu   11358 Nov  8 17:00 LICENSE.txt
drwxrwxr-x  2 ubuntu ubuntu    4096 Jan 22 00:02 logs/
-rw-r--r--  1 ubuntu ubuntu     897 Nov  8 17:00 NOTICE.txt
-rw-r--r--  1 ubuntu ubuntu   96101 Nov  8 17:00 pom.xml
-rw-r--r--  1 ubuntu ubuntu    1358 Nov  8 17:00 README.txt
drwxr-xr-x  2 ubuntu ubuntu    4096 Nov  8 17:01 sbin/
drwxr-xr-x  3 ubuntu ubuntu    4096 Nov  8 17:00 security/
drwxr-xr-x  9 ubuntu ubuntu    4096 Nov  8 17:00 src/
ubuntu@ip-10-0-0-137:~/pinpoint/quickstart/hbase/hbase-0.94.25$ cd logs/
ubuntu@ip-10-0-0-137:~/pinpoint/quickstart/hbase/hbase-0.94.25/logs$ ll

```


텍스트 스크립트


#!/usr/bin/env bash

this="${BASH_SOURCE-$0}"
while [ -h "$this" ]; do
  ls=`ls -ld "$this"`
  link=`expr "$ls" : '.*-> \(.*\)$'`
  if expr "$link" : '.*/.*' > /dev/null; then
    this="$link"
  else
    this=`dirname "$this"`/"$link"
  fi
done

# convert relative path to absolute path
bin=`dirname "$this"`
script=`basename "$this"`
bin=`cd "$bin">/dev/null; pwd`
this="$bin/$script"

BASE_DIR=`dirname "$bin"`
WEB_DIR=$BASE_DIR/web



----------------------
```bash

#!/usr/bin/env bash

this="${BASH_SOURCE-$0}"
while [ -h "$this" ]; do
  ls=`ls -ld "$this"`
  link=`expr "$ls" : '.*-> \(.*\)$'`
  if expr "$link" : '.*/.*' > /dev/null; then
    this="$link"
  else
    this=`dirname "$this"`/"$link"
  fi
done

# convert relative path to absolute path
bin=`dirname "$this"`
script=`basename "$this"`
bin=`cd "$bin">/dev/null; pwd`
this="$bin/$script"

BASE_DIR=`dirname "$bin"`
WEB_DIR=$BASE_DIR/web
```
------------------





```python
import httplib2
import sys

from apiclient.discovery import build
from oauth2client.file import Storage
from oauth2client.client import flow_from_clientsecrets

from pprint import pprint
import argparse
from oauth2client import tools

argparser = argparse.ArgumentParser(
    description=__doc__,
    formatter_class=argparse.RawDescriptionHelpFormatter,
    parents=[tools.argparser])

flags = argparser.parse_args(sys.argv[1:])

```


테스트

```bash

ubuntu@ip-10-0-0-137:~/pinpoint/quickstart/hbase/hbase-0.94.25/logs$ tail -f hbase-ubuntu-master-ip-10-0-0-137.log
2015-01-22 01:57:48,303 INFO org.apache.hadoop.hbase.master.LoadBalancer: Skipping load balancing because balanced cluster; servers=1 regions=64 average=64.0 mostloaded=64 leastloaded=64
2015-01-22 01:57:48,303 INFO org.apache.hadoop.hbase.master.LoadBalancer: Skipping load balancing because balanced cluster; servers=1 regions=16 average=16.0 mostloaded=16 leastloaded=16
2015-01-22 01:57:48,303 INFO org.apache.hadoop.hbase.master.LoadBalancer: Skipping load balancing because balanced cluster; servers=1 regions=8 average=8.0 mostloaded=8 leastloaded=8
2015-01-22 01:57:48,303 INFO org.apache.hadoop.hbase.master.LoadBalancer: Skipping load balancing because balanced cluster; servers=1 regions=1 average=1.0 mostloaded=1 leastloaded=1
2015-01-22 01:57:48,303 INFO org.apache.hadoop.hbase.master.LoadBalancer: Skipping load balancing because balanced cluster; servers=1 regions=16 average=16.0 mostloaded=16 leastloaded=16
2015-01-22 01:57:48,303 INFO org.apache.hadoop.hbase.master.LoadBalancer: Skipping load balancing because balanced cluster; servers=1 regions=1 average=1.0 mostloaded=1 leastloaded=1
2015-01-22 01:57:48,303 INFO org.apache.hadoop.hbase.master.LoadBalancer: Skipping load balancing because balanced cluster; servers=1 regions=8 average=8.0 mostloaded=8 leastloaded=8
2015-01-22 01:57:48,303 INFO org.apache.hadoop.hbase.master.LoadBalancer: Skipping load balancing because balanced cluster; servers=1 regions=1 average=1.0 mostloaded=1 leastloaded=1
2015-01-22 01:57:48,317 DEBUG org.apache.hadoop.hbase.client.MetaScanner: Scanning .META. starting at row= for max=2147483647 rows using org.apache.hadoop.hbase.client.HConnectionManager$HConnectionImplementation@7617b052
2015-01-22 01:57:48,342 DEBUG org.apache.hadoop.hbase.master.CatalogJanitor: Scanned 131 catalog row(s) and gc'd 0 unreferenced parent region(s)
```