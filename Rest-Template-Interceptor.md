1. From your comment above , what is your actual use-cases that it cannot handle ? I think ClientHttpRequestInterceptor is already quite flexible enough to implement any complex logic to intercept request and response. As your question does not provide any information about how you need to intercept , I can only give a general example to show what the ClientHttpRequestInterceptor can offer .

https://stackoverflow.com/questions/57516825/resttemplate-interceptor

To configure the RestTemplate to use an interceptor :

RestTemplate rt = new RestTemplate();
List<ClientHttpRequestInterceptor> interceptors= new ArrayList<ClientHttpRequestInterceptor>();
inteceptors.add(new MyClientHttpRequestInterceptor());

public class MyClientHttpRequestInterceptor implements ClientHttpRequestInterceptor{

    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body, ClientHttpRequestExecution execution)
            throws IOException {

        //The HTTP request and its body are intercepted here which you can log them or modify them. e.g.
        System.out.println("Log the HTTP request header: " + request.getHeaders());

        //Modify the HTTP request header....
        request.getHeaders().add("foo", "fooValue");

        //Throw exception if you do not want to send the HTTP request

        //If it is at the end of the interceptor chain , call execution.execute() to confirm sending the HTTP request will return the response in ClientHttpResponse
        //Otherwise, it will pass the request to the next interceptor in the chain to process
        ClientHttpResponse response= execution.execute(request, body);

        //The HTTP response is intercepted here which you can log them or modify them.e.g.
        System.out.println("Log the HTTP response header: " + response.getHeaders());

        //Modify the HTTP response header
        response.getHeaders().add("bar", "barValue");

        return response;
    }
}

2. There are two ways interceptor can be implemented in spring. Directly implementing an interface called HandleInterceptor or Extending HandleInterceptorAdapter.

https://medium.com/@dila.gurung/intercepting-incoming-request-using-springs-interceptor-bc1300e03f9