JSONArray json = JSONArray.fromObject(str);
List<Node> nodes= (List<Node>)JSONArray.toCollection(json, Node.class);

StringUtil.isNotNullOrEmpty(str);
String[] ids = str.split(",");
List<String> list= Arrays.asList(ids);
list.contains("test")