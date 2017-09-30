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