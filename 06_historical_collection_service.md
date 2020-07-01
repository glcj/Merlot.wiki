# Historical Collection Service (HCS)

## Introduction to Apache IoTDB

## IoTDB HCS



4.2.1 Enterprise Level

4.2.2 Site Level

4.2.3 Area Level

4.2.4 Process cell Level

4.2.5 Unit Level

4.2.6 Equipment module Level

4.2.7 Control Module level.






.| Column 1 | Column 2 | Column 3 | Column 4 | Column 5
 -|----------|----------|----------|----------|---------
  | Measured/Initiating Variable | Variable Modifier | Readout/Passive Function | Output/Active Function | Function Modifier
A | Analysis | |Alarm | | |
B |Burner, Combustion | |User’s Choice |User’s Choice |User’s Choice |
C |User’s Choice | | |Control  |Close |





Prefix: Process cell, Area or plant location.

Suffix: Consecutive letter to differentiate instruments that have the same functionality within the control loops.



```
################################################################################
#
#    Licensed to the Apache Software Foundation (ASF) under one or more
#    contributor license agreements.  See the NOTICE file distributed with
#    this work for additional information regarding copyright ownership.
#    The ASF licenses this file to You under the Apache License, Version 2.0
#    (the "License"); you may not use this file except in compliance with
#    the License.  You may obtain a copy of the License at
#
#       http://www.apache.org/licenses/LICENSE-2.0
#
#    Unless required by applicable law or agreed to in writing, software
#    distributed under the License is distributed on an "AS IS" BASIS,
#    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
#    See the License for the specific language governing permissions and
#    limitations under the License.
#
################################################################################

 dataSourceName = iotdb
 osgi.jdbc.driver.name = IoTDB
 user = root
 password = root
 url = jdbc:iotdb://localhost:6667/

```


## IoTDB Sync





file _iotdb-sync-client.properties_

```
#
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
#

# Sync receiver server address
server_ip=127.0.0.1

# Sync receiver server port
server_port=5555

# The period time of sync process, the time unit is second.
sync_period_in_second=600

# This parameter represents storage groups that participate in the synchronization task, which distinguishes each storage group by comma.
# If the list is empty, it means that all storage groups participate in synchronization.
# By default, it is empty list.
# sync_storage_groups = root.sg1, root.sg2

# The maximum number of retry when syncing a file to receiver fails.
max_number_of_sync_file_retry=5

```




## IoTDB Server

## IoTDB EPICS Archiver

## IoTDB Grafana


##Links

1. ISA88, Batch Control. https://www.isa.org/isa88/
2.
