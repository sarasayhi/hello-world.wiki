Map<String,AnimalBean> map = new HashMap<>();
        String path = Thread.currentThread().getContextClassLoader().getResource("1111111.txt").getPath();
        ObjectOutputStream objOut = null;
        ObjectInputStream objIn = null;
        try {
            objOut  =new ObjectOutputStream(new FileOutputStream(new File(path)));
            map.put("1",new AnimalBean("1","1",2));
            map.put("2",new AnimalBean("2","1",2));
            map.put("3",new AnimalBean("3","1",2)
);
            objOut.writeObject(map);
            objOut.flush();
            System.out.println("write object success!");
            objIn =new ObjectInputStream(new FileInputStream(new File(path)));
            Map<String,AnimalBean> readMap=(Map<String,AnimalBean>)objIn.readObject();


public class DBCacheService {
  private static Map<String, User> dbCache = null;
  
  private DBCacheService(){
    
  }
  
  public static void init(){
    
    if (null == dbCache) {
      synchronized(DBCacheService.class){
        if (null == dbCache){
          
          Map<String, User> userList = DBUtil.readJson();
          if(null == userList){
            dbCache = new HashMap<>();
          }
          
        }
      }
    }
  }
  
  public static void set(){
    
  }
  
  public static void get(){
    
  }
  
  public static void contains(){
    
  }

 
}
