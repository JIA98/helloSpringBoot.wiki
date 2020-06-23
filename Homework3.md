## Spring Boot를 활용하여 Product에 대한 CRUD 메소드를 제공하는 REST API를 구현하라.

 #### 조건)
 > + Database 이름: helloProductDB-학번, 예) helloProductDB-191111
 > + Product Table 이름: productTable
 > + data.sql를 이용하여 미리 10개 이상의 Product 생성
 > + Spring Security 기능은 사용하지 않음
 > + Postman을 활용하여 API 요청 및 응답 메시지를 보일 것

#### 1) Main URL: http://localhost:9090/api/v1/ 
![mainURL](https://github.com/JIA98/helloSpringBoot/blob/master/src/main/resources/result/mainURL.PNG)

#### 2) API method
- Create/Add(POST): create new product
  > POST http://localhost:9090/api/v1/products   
  >  새로운 product를 만든다.   
 ![CreateProduct](https://github.com/JIA98/helloSpringBoot/blob/master/src/main/resources/result/create.png)
- Retrieve/Get (GET):
  > - Get full list of products:   
          http://localhost: 9090/api/v1/products   
          ![allProduct](https://github.com/JIA98/helloSpringBoot/blob/master/src/main/resources/result/allProduct.png)   

  > - Get details of products with id=N:   
          http://localhost:8080/api/v1/products/{id}   
          ![detail](https://github.com/JIA98/helloSpringBoot/blob/master/src/main/resources/result/detail.png)   

  > - Fetch all products of a category:   
          http://localhost:9090/api/v1/products/category/{category}   
          ![category](https://github.com/JIA98/helloSpringBoot/blob/master/src/main/resources/result/category.png)   

- Update (PUT): modify values of product with id=N
  > - PUT http://localhost: 9090/api/v1/products/{id}   
       ![update](https://github.com/JIA98/helloSpringBoot/blob/master/src/main/resources/result/update.PNG)
- Delete (DELETE): delete product with id=N
  > - DELETE http://localhost:9090/api/v1/products/{id}   
       ![delete](https://github.com/JIA98/helloSpringBoot/blob/master/src/main/resources/result/delete.png)
#### 3) Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡쳐해서 보여라.   ![mappings](https://github.com/JIA98/helloSpringBoot/blob/master/src/main/resources/result/URLMappings.png)
     

