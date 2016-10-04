Welcome to the helloMVC wiki!

DoLogin.java , DoRegister.java , Home.java , Customer.java , CustomerService.java
error.jsp, loginForm.jsp , loginFail.jsp , loginSuccess.jsp , registerForm.jsp , registerSuccess.jsp 

HelloMVC는 회원가입을 하는 소스와 로그인을 하는 소스를 포함한 것이다.

시작화면인 index.jsp를 통해 회원가입과 로그인중 택하라는 코드를 적어놓고, Home.java를 만들어 놓아 회원가입을 한다하면 registerForm.jsp로 이동, 로그인을 한다하면 loginForm.jsp으로 이동하게 한다.
고객의 정보를 담을 수 있는 클래스인 Customer.java를 만들어 놓는다.
registerForm에서 입력한 정보는 register을 누르게 되면 DoRegister.java로 이동, 입력한 아이디를 사용하는 고객이 있는지 없는지를 판별하기 위해 CustomerService 객체를 만든 뒤 findCustomer()를 호출한다. 만약 return값이 있다면 error.jsp로 이동하게 만들고 없다면 addCustomer()를 호출하여 고객의 정보를 담은 뒤에 registerSuccess.jsp로 이동하게 한다.

loginForm에서 입력한 아이디와 비밀번호가 존재하는지를 판별하기 위해 DoLogin.java로 이동하게 한다. CustomerService에 존재하는 고객의 명단을 받기위한 객체를 만든 뒤 login()를 호출한다. 만약 아이디와 비밀번호가 존재한다면 명단에 존재하는 고객의 정보를 리턴시켜 loginSuccess.jsp로 이동하게 한다. 존재하지 않는다면 loginFail.jsp로 이동한다. 

