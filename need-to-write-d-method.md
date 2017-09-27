public void deleteDeviceBatch(List<Long> ids);

public List<Device> getDeviceByName(String name,int pageNum, int pageSize);

public List<Device> getDeviceByAreaId(int areaId,int pageNum, int pageSize);
1.	添加设备
2.	批量删除设备
3.	获取设备列表 分页
4.	搜索设备列表
5.	修改设备信息
