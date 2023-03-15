AuditValue 处理写入编码转换 : freesql打印sql语句是：INSERT INTO articulo(ID, CN) VALUES('1', 'Ð¬×Ó')，为什么执行就变成1 D?¡Á¨？

https://github.com/dotnetcore/FreeSql/issues/1241

```
var s = "鞋子";
byte[] bytesStr1 = Encoding.GetEncoding("gb2312").GetBytes(s);
var ss = Encoding.GetEncoding("latin1").GetString(bytesStr1);  //Ð¬×Ó
```

```
fsql.Aop.AuditValue += (s, e) =>
                {
                    if (e.Property.PropertyType == typeof(string) && e.Value != null && !string.IsNullOrWhiteSpace(e.Value.ToString()))
                    {
                        byte[] bytesStr1 = Encoding.GetEncoding("gb2312").GetBytes(e.Value.ToString());
                        e.Value = Encoding.GetEncoding("latin1").GetString(bytesStr1);
                    }
                };

var aa = _articuloRepository.Orm.Insert(entity).ToSql();
var ss = await _articuloRepository.Orm.Insert(entity).ExecuteAffrowsAsync();
或者
await _articuloRepository.InsertAsync(entity);
```
freesql打印sql语句是：INSERT INTO `articulo`(`ID`, `CN`) VALUES('1', 'Ð¬×Ó')，为什么执行就变成1 D?¡Á¨？

AuditDataReader 读取编码转换
