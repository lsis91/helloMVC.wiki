Welcome to the helloMVC wiki!

DOLOGIN.JAVA  설명 

CustomerService service = (CustomerService) CustomerService.getInstance() ; 
Customer customer = service.login(id,password); //customer의 id와 password 을 업로드 받아온다 request.setAttribute("customerList", customer); //customerList가 customer로 바뀌게된다. 


DoRegister.java 설명

    String id = request.getParameter("id"); //
    String password = request.getParameter("password");
    String name = request.getParameter("name");
    String gender = request.getParameter("gender");
    String email = request.getParameter("email");

    // Perform business logic. Return a bean as a result.
    CustomerService service = (CustomerService) CustomerService.getInstance(); //CustomerService객체에 접근

    service.addCustomer(new Customer(id, password, name, gender, email)); //Customer의 정보를 추가하기위해 사용 