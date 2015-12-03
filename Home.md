## FAQ

#### “AccessKeyId should not be empty or null”异常
 
目前观察到会出现这个异常的情形有两种：
1. Hive中drop table
2. MR作业设置DistributedCache

Spark作业在使用过程中表现正常。问题的原因是OSS FS实现在初始化时无法正确获得“AccessKeyId”等信息。导致这个问题的原因很多，目前还没有很好的解法，建议用户通过OSS URI中指定AK和endpoint的方式来读写OSS资源。

#### “NoSuchKey”异常

```
INFO aliyun.oss: [Server]Unable to execute HTTP request: Not Found 
[ErrorCode]: NoSuchKey 
[RequestId]: 566004DE9C9E589C5C02EA7F 
[HostId]: null 
```

注意这是Info级别的日志，不影响用户作业的执行。出现这个问题的原因是，sdk底层在check oss文件是否存在时，由OSS sdk抛出来的。
