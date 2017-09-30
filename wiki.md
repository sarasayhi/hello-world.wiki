@Api
@RestController
@RequestMapping("/deviceService")
public class DeviceController {

    @Autowired
    DeviceService deviceService;

    @RequestMapping(value = "/test",  method = RequestMethod.GET, produces = {"application/json;charset=UTF-8"})
    public String test() {
        return "[yes]";
//       异常： 1.参数不合法 2.不存机构 3.保存不成功
    }

    @RequestMapping(value = "/device/add",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<Device> saveDevice(@RequestBody String params) {
        System.out.println(params);
        //1.json字符串转换为对象时做异常处理
        DeviceVO deviceBaseParams = JSON.parseObject(params, DeviceVO.class);
//        //2.检查设备信息所有字段是否为空，是否合法 ip地址
//        Device device = JSON.parseObject(s, Device.class);
        //3.检查组织机构id是否合法、存在
//        4.执行保存
//        deviceService.saveDevice(device);
        return new BaseResult<Device>(ConstParameter.DEVICE_TYPE,CodeConstant.SUCCESS,"设备添加成功",deviceBaseParams.getDevice());
//       异常： 1.参数不合法 2.不存机构 3.保存不成功
    }

    @RequestMapping(value = "/device/delete",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<List<Long>> delDeviceBatch(@RequestBody String params) {
        //1.json字符串转换为对象时做异常处理
        SingleVO<List<Long>> deviceBaseParams = JSON.parseObject(params, SingleVO.class);
        //2.检查设备信息所有字段是否为空，是否合法
        System.out.println("test");
        List<Long> ids = deviceBaseParams.getData();
        //3.检查组织机构id是否合法、存在 + 检查设备ids是否属于同一个组织机构id
//        deviceService.delDeviceBatch(ids);
//        返回删除设备信息
        return new BaseResult(ConstParameter.DEVICE_TYPE,CodeConstant.SUCCESS,"设备删除成功",ids);
    }

    @RequestMapping(value = "/device/list",  method = RequestMethod.GET, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<List<Device>> getDeviceListByAreaId(@RequestBody String params) {
        //1.json字符串转换为对象时做异常处理
        SingleVO<Long> singleVO = JSON.parseObject(params, SingleVO.class);//检查过来的是否是组织机构id
        //2.检查设备信息所有字段是否为空，是否合法

        //3.检查组织机构id是否合法、存在
        DeviceBO deviceBO = new DeviceBO(singleVO.getPageable(),singleVO.getData());
//        List<Device> list = deviceService.getDeviceListByAreaId(deviceBO);
        return new BaseResult(ConstParameter.DEVICE_TYPE,CodeConstant.SUCCESS,"通过组织机构获取设备成功",null);
    }

    @RequestMapping(value = "/device/search",  method = RequestMethod.GET, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult getDeviceListByName(@RequestBody String params) {
        //1.json字符串转换为对象时做异常处理
        SingleVO<String> singleVO = JSON.parseObject(params, SingleVO.class);
        //2.检查设备信息所有字段是否为空，是否合法
        //3.检查组织机构id是否合法、存在
        DeviceBO deviceBO = new DeviceBO(singleVO.getPageable(),singleVO.getData());
//        List<Device> list = deviceService.getDeviceListByName(deviceBO);
        return new BaseResult(ConstParameter.DEVICE_TYPE,CodeConstant.SUCCESS,"通过名称或ip获取设备成功",null);
    }

    @RequestMapping(value = "/device/update",  method = RequestMethod.GET, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult updateDevice(@RequestBody String params) {
        //1.json字符串转换为对象时做异常处理
        DeviceVO deviceBaseParams = JSON.parseObject(params, DeviceVO.class);
        //2.检查设备信息所有字段是否为空，是否合法
        Device device = deviceBaseParams.getDevice();
//        deviceService.updateDevice(device);
        //3.检查组织机构id是否合法、存在
        return new BaseResult(ConstParameter.DEVICE_TYPE,CodeConstant.SUCCESS,"更新设备成功",device);
    }

    //    @RequestMapping(value = "/device/add/{params}",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
//    @ResponseBody
//    public BaseResult<Device> test(String params) {
//        System.out.println(params);
//        //1.json字符串转换为对象时做异常处理
//        DeviceVO deviceBaseParams = JSON.parseObject(params, DeviceVO.class);
////        //2.检查设备信息所有字段是否为空，是否合法 ip地址
////        Device device = JSON.parseObject(s, Device.class);
//        //3.检查组织机构id是否合法、存在
////        4.执行保存
////        deviceService.saveDevice(device);
//        return new BaseResult(ConstParameter.DEVICE_TYPE,CodeConstant.SUCCESS,"设备添加成功",deviceBaseParams);
////       异常： 1.参数不合法 2.不存机构 3.保存不成功
//    }