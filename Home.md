Welcome to the helloMVC wiki!

DoLogin.java , DoRegister.java , Home.java , Customer.java , CustomerService.java
error.jsp, loginForm.jsp , loginFail.jsp , loginSuccess.jsp , registerForm.jsp , registerSuccess.jsp 

HelloMVC는 회원가입을 하는 소스와 로그인을 하는 소스를 포함한 것이다.

시작화면인 index.jsp를 통해 회원가입과 로그인중 택하라는 코드를 적어놓고, Home.java를 만들어 놓아 회원가입을 한다하면 registerForm.jsp로 이동, 로그인을 한다하면 loginForm.jsp으로 이동하게 한다.
고객의 정보를 담을 수 있는 클래스인 Customer.java를 만들어 놓는다.
registerForm에서 입력한 정보는 register을 누르게 되면 DoRegister.java로 이동, 입력한 아이디를 사용하는 고객이 있는지 없는지를 판별하기 위해 CustomerService 객체를 만든 뒤 findCustomer()를 호출한다. 만약 return값이 있다면 error.jsp로 이동하게 만들고 없다면 addCustomer()를 호출하여 고객의 정보를 담은 뒤에 registerSuccess.jsp로 이동하게 한다.

loginForm에서 입력한 아이디와 비밀번호가 존재하는지를 판별하기 위해 DoLogin.java로 이동하게 한다. CustomerService에 존재하는 고객의 명단을 받기위한 객체를 만든 뒤 login()를 호출한다. 만약 아이디와 비밀번호가 존재한다면 명단에 존재하는 고객의 정보를 리턴시켜 loginSuccess.jsp로 이동하게 한다. 존재하지 않는다면 loginFail.jsp로 이동한다. 

request.setCharacterEncoding("euc-kr"); 이 코드를 추가하여 한글이 에러없이 나오게 설정하였다.

CustomerService.java
public Customer login(String id,String password) {
		
	CustomerService service = (CustomerService) CustomerService.getInstance();
	Customer customer = service.findCustomer(id); 고객의 명단에서 id가 있는지 없는지 판별하는 코드이다.
	if(customer != null) { 입력한 아이디와 고객의 명단에 있는 아이디가 똑같을 경우
	     if( password.equals(customer.getPassword())) 로그인창에서 입력한 비밀번호와 고객의 비밀번호가 같을경우  
	         return(customers.get(id.toLowerCase())); 고객의 정보를 리턴하여 loginSuccess.jsp로 이동
	         else 
	    	      return null; 다르다면 error.jsp로 이동
		}
	     else 
	         return null;  다르다면 error.jsp로 이동
	   }


DoRegister.jsp
 if(customer == null ) { //고객의 아이디가 존재하지 않는다면 
    	  
			service.addCustomer(new Customer(id,password,name,gender,email)); 고객의 정보를 업데이트
			customer = service.findCustomer(id); 다시한번 고객의 정보를 받음 
			request.setAttribute("customer", customer); 
			page ="view/registerSuccess.jsp";
      }
		
 else  {
			page ="view/error.jsp";
      }


