@Configuration
@EnableSwagger2
public class SwaggerConfig {
    @Bean
    public Docket createRestApi() {
        return new Docket(DocumentationType.SWAGGER_2).apiInfo(apiInfo())
                .select()
                .apis(RequestHandlerSelectors
                        .basePackage("com.hikvision.ga.cmss"))
                .paths(PathSelectors.any()).build();
    }

    private ApiInfo apiInfo() {
        return new ApiInfoBuilder().title("Cmss 接口说明")
                .description("Cmss平台接口说明文档").contact(new Contact("TeamFour", "www.hikvision.com", "CMSS@hikvision.com"))
                .version("1.0").build();
    }
}

  <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger-ui</artifactId>
            <version>2.7.0</version>
        </dependency>

        @Test
        public void getByAreaIdAndPage() {
            Sort sort = new Sort(Sort.Direction.ASC,"id");
            Pageable pageable = new PageRequest(1,5,sort);
            List<Device> devices = deviceRepository.getDeviceByAreaIdAndPage(555L, pageable);
            Iterator<Device> iterator = devices.iterator();
            System.out.println("yes");
            if(devices.isEmpty()){
                System.out.println("mygod");
            }
            while (iterator.hasNext()) {
                Device d = iterator.next();
                System.out.print(d.toString());
            }
        }

        @Test
        public void getByNameAndPage() {
            Sort sort = new Sort(Sort.Direction.ASC,"id");
            Pageable pageable = new PageRequest(1,5,sort);
            List<Device> devices = deviceRepository.getDeviceByNameAndPage("10.", pageable);
            Iterator<Device> iterator = devices.iterator();
            System.out.println("yes");
            while (iterator.hasNext()) {
                Device d = iterator.next();
                System.out.print(d.toString());
            }
        }