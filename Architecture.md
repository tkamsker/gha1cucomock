# gha1cucomock

Below are three solid variants to mock services when you only have API specs (WSDL from an ESB) and you already use
Docker & Docker Compose. I’ll rank them from most practical / recommended to
more advanced or specialized, and include detailed how-tos for each.
________________________________________
✅ Variant 1 (Recommended): SOAP Mock Server using WireMock + WSDL-derived stubs
Best when:

You want fast setup

Deterministic responses

Easy integration in CI/CD

Minimal custom code

WireMock works very well for SOAP over HTTP, even though it’s more famous for REST.
Architecture
System Under Test
   |
   |--> WireMock (Docker)
           |
           +-- SOAP request matching (XPath)
           +-- Static or templated SOAP responses

________________________________________
Step-by-Step How-To
1. Extract SOAP operations from WSDL

From the WSDL:

Identify:

Endpoint path

SOAPAction

Request XML structure

Response XML structure

You don’t need full code generation — just example request/response XML.
________________________________________
2. Create WireMock mappings
Directory structure
wiremock/
├── mappings/
│   └── getCustomer.xml.json
└── __files/
    └── getCustomerResponse.xml

________________________________________
3. Mapping file (SOAP request matching)
mappings/getCustomer.xml.json
{
  "request": {
    "method": "POST",
    "url": "/CustomerService",
    "headers": {
      "SOAPAction": {
        "contains": "GetCustomer"
      }
    },
    "bodyPatterns": [
      {
        "matchesXPath": "//*[local-name()='GetCustomerRequest']"
      }
    ]
  },
  "response": {
    "status": 200,
    "headers": {
      "Content-Type": "text/xml; charset=utf-8"
    },
    "bodyFileName": "getCustomerResponse.xml"
  }
}

________________________________________
4. SOAP response file
__files/getCustomerResponse.xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:cus="http://example.com/customer">
   <soapenv:Body>
      <cus:GetCustomerResponse>
         <cus:id>123</cus:id>
         <cus:name>John Doe</cus:name>
      </cus:GetCustomerResponse>
   </soapenv:Body>
</soapenv:Envelope>

________________________________________
5. Docker Compose setup
version: "3.8"

services:
  soap-mock:
    image: wiremock/wiremock:3.5.4
    container_name: soap-mock
    ports:
      - "8089:8080"
    volumes:
      - ./wiremock/mappings:/home/wiremock/mappings
      - ./wiremock/__files:/home/wiremock/__files


Start it:
docker compose up -d

________________________________________
6. Point your application to the mock

Change ESB endpoint:
http://soap-mock:8080/CustomerService

________________________________________
Pros / Cons

✅ Very fast

✅ No coding

✅ Perfect for CI

❌ Limited business logic
________________________________________
⚙️ Variant 2: Generated SOAP Mock using SoapUI + Docker
Best when:

You have large, complex WSDLs

You want request validation against schema

You need multiple scenarios (faults, edge cases)
________________________________________
Architecture
System Under Test
   |
   |--> SoapUI Mock Service (Docker)

________________________________________
Step-by-Step How-To
1. Create SoapUI project

Open SoapUI

Import WSDL

Right-click → Generate MockService

Generate:

One mock per port

Automatic request/response mapping
________________________________________
2. Customize responses

Use:

Static XML

XPath-based dispatch

Fault responses
________________________________________
3. Export project

Save as:
mock-project.xml

________________________________________
4. Dockerfile for SoapUI
FROM smartbear/soapuios:5.7.0

COPY mock-project.xml /project.xml

CMD ["mockservicerunner.sh", "-p", "8080", "/project.xml"]

________________________________________
5. Docker Compose
services:
  soapui-mock:
    build: .
    ports:
      - "8088:8080"

________________________________________
6. Run
docker compose up --build

________________________________________
Pros / Cons

✅ Best WSDL fidelity

✅ Schema validation

✅ Fault simulation

❌ Heavier

❌ Slower startup
________________________________________
🧠 Variant 3: Custom Mock Service (Spring Boot or Node.js) generated from WSDL
Best when:

You need stateful behavior

Conditional logic

Data persistence

Long-term replacement of ESB
________________________________________
Architecture
System Under Test
   |
   |--> Custom SOAP Mock (Docker)
           |
           +-- Business logic
           +-- Dynamic responses

________________________________________
Step-by-Step How-To (Java Spring Boot example)
1. Generate code from WSDL
wsimport -keep -p com.example.soap mock.wsdl

________________________________________
2. Create SOAP endpoint
@Endpoint
public class CustomerEndpoint {

    @PayloadRoot(
        namespace = "http://example.com/customer",
        localPart = "GetCustomerRequest"
    )
    @ResponsePayload
    public GetCustomerResponse getCustomer(
        @RequestPayload GetCustomerRequest request) {

        GetCustomerResponse response = new GetCustomerResponse();
        response.setId(request.getId());
        response.setName("Mock User");
        return response;
    }
}

________________________________________
3. Dockerize
FROM eclipse-temurin:17-jre
COPY target/mock-service.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]

________________________________________
4. Docker Compose
services:
  custom-soap-mock:
    build: .
    ports:
      - "8087:8080"

________________________________________
Pros / Cons

✅ Full control

✅ Stateful mocks

✅ Production-like behavior

❌ Highest effort

❌ Requires maintenance
________________________________________
🏆 Recommendation Summary

Use Case

Best Variant

Fast mocking, CI pipelines
Variant 1 – WireMock

Complex WSDL, schema validation
Variant 2 – SoapUI

Stateful, logic-heavy integration tests
Variant 3 – Custom Service
________________________________________

If you want, I can:

Convert one of your WSDLs into a ready WireMock setup

Provide SOAP fault mocks

Design a mock strategy per environment (local / CI / test)