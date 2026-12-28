# Web Fuzzing

## 1. Understanding Fuzzing and Brute-Forcing

### 1.1 Fuzzing

**Definition:** Fuzzing is a testing technique where we send unexpected, invalid, or unusual inputs to an application to observe its behavior and discover potential vulnerabilities.

**Simple Explanation:** We give an application different types of unusual inputs to see how it reacts.

### 1.2 Brute-Forcing

**Definition:** Brute-forcing is a testing technique where we systematically try many possible values to find the correct value.

**Simple Explanation:** We try many possible values one by one until we find a match.

### Fuzzing vs. Brute-Forcing

| Fuzzing | Brute-Forcing |
|---|---|
| Tests unusual or unexpected inputs. | Tries many possible values. |
| Observes application behavior. | Attempts to find a matching value. |
| Helps discover unexpected behavior and vulnerabilities. | Helps discover valid values or resources. |

**Remember:**
- Fuzzing = Testing different inputs.
- Brute-Forcing = Trying many possible values.

---

## 2. Why Fuzz Web Applications?

Web applications handle sensitive information and important online activities. Because of their complexity, they may contain security weaknesses that are difficult to find through manual testing alone.

Web fuzzing helps automate testing and discover potential vulnerabilities.

### Benefits of Web Fuzzing

**1. Uncovering Hidden Vulnerabilities**

Fuzzing can discover vulnerabilities that traditional testing methods might miss by sending unexpected inputs and observing unusual application behavior.

**2. Automating Security Testing**

Fuzzing tools automatically generate and send test inputs, reducing repetitive manual work and saving time.

**3. Simulating Real-World Attacks**

Fuzzers can simulate unexpected input patterns to help identify security weaknesses before attackers exploit them.

**4. Strengthening Input Validation**

Fuzzing helps identify weaknesses in input validation, which may lead to vulnerabilities such as:

- SQL Injection (SQLi).
- Cross-Site Scripting (XSS).

**5. Improving Code Quality**

Fuzzing helps developers discover bugs and errors so they can improve application stability and security.

**6. Continuous Security**

Fuzzing can be integrated into the Software Development Life Cycle (SDLC) and Continuous Integration / Continuous Deployment (CI/CD) pipelines to perform regular security testing.

---

## 3. Web Fuzzing Tools

### 3.1 FFUF (Fuzz Faster U Fool)

**Definition:** FFUF is a fast web fuzzing tool written in Go. It is commonly used to discover directories, files, parameters, and other web resources.

**Main Features:**
- Directory and File Enumeration.
- Parameter Discovery.
- HTTP Request Fuzzing.
- Virtual Host Discovery.
- Testing Different Input Values.

### 3.2 Gobuster

**Definition:** Gobuster is a command-line tool written in Go that helps discover hidden web resources and subdomains.

**Main Features:**
- Content Discovery.
- DNS Subdomain Enumeration.
- Virtual Host Discovery.
- WordPress Content Detection.

### 3.3 Feroxbuster

**Definition:** Feroxbuster is a fast content discovery tool that uses wordlists to discover web directories and files.

**Main Features:**
- Recursive Scanning.
- Unlinked Content Discovery.
- High-Performance Scanning.
- Directory and File Enumeration.

### 3.4 Wfuzz / Wenum

**Definition:** Wfuzz and Wenum are web fuzzing tools used to test different parts of HTTP requests and discover web application resources.

**Main Features:**
- Directory and File Enumeration.
- Parameter Discovery.
- Brute-Force Testing.
- HTTP Request Fuzzing.

---

## 4. Directory Fuzzing

### 4.1 Uncovering Hidden Assets

**Definition:** Directory fuzzing is a technique used to discover hidden directories, files, and endpoints on a web application.

Web applications may contain resources that are not directly accessible through their main interface.

These hidden resources may reveal useful information during authorized security testing.

**What Can We Discover?**

**1. Sensitive Data**
- Backup files.
- Configuration files.
- Log files.
- Potentially exposed information.

**2. Outdated Content**
- Older versions of files.
- Outdated scripts.
- Potentially vulnerable resources.

**3. Development Resources**
- Test environments.
- Staging websites.
- Administrative panels.

**4. Hidden Functionalities**
- Undocumented features.
- Hidden endpoints.
- Additional application functionality.

### Directory Fuzzing with FFUF

**Example Command:**

```bash
ffuf -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt \
-u http://154.57.164.64:35851/FUZZ
```

**Command Explanation:**

- `ffuf` = Runs the FFUF tool.
- `-w` = Specifies the wordlist.
- `-u` = Specifies the target URL.
- `FUZZ` = The position where FFUF inserts each wordlist entry.

### File Fuzzing

**Definition:** File fuzzing is used to discover files with different names and extensions on a web server.

**Example Command:**

```bash
ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt \
-u http://IP:PORT/w2ksvrus/FUZZ \
-e .php,.html,.txt,.bak,.js -v
```

**Command Explanation:**

- `-w` = Specifies the wordlist.
- `-u` = Specifies the target URL.
- `FUZZ` = Position where wordlist entries are inserted.
- `-e` = Specifies file extensions to test.
- `-v` = Enables verbose output.

---

## 5. Recursive Fuzzing

**Definition:** Recursive fuzzing is a technique where a fuzzing tool automatically explores discovered directories and continues searching for additional directories and files inside them.

### Why Use Recursive Fuzzing?

**1. Efficiency**

Automatically discovers nested directories and saves time compared to manual exploration.

**2. Thoroughness**

Explores different levels of directory structures and reduces the chance of missing hidden resources.

**3. Reduced Manual Effort**

You do not need to manually enter every newly discovered directory. The tool handles recursive scanning.

**4. Scalability**

Useful when testing large web applications with many directories and resources.

### Recursive Fuzzing with FFUF

**Example 1:**

```bash
ffuf -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt \
-ic -v -u http://IP:PORT/FUZZ -e .html -recursion
```

**Example 2: HTB Lab**

```bash
ffuf -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt \
-ic -u http://154.57.164.71:38562/FUZZ \
-e .html,.php -recursion -recursion-depth 2 -rate 500
```

**Important Options:**

| Option | Meaning |
|---|---|
| `-ic` | Ignore wordlist comments. |
| `-v` | Enable verbose output. |
| `-e` | Specify file extensions. |
| `-recursion` | Enable recursive fuzzing. |
| `-recursion-depth` | Set the maximum recursion depth. |
| `-rate` | Set the maximum number of requests per second. |

---

## 6. Parameter and Value Fuzzing

**Definition:** Parameter fuzzing is a technique used to discover or test parameters in HTTP requests by inserting different values into them.

Parameters can be included in GET requests, POST requests, HTTP headers, and request bodies.

### 6.1 GET Request Fuzzing with Wenum

**Definition:** A GET request sends information through URL parameters.

**Example Command:**

```bash
wenum -w /usr/share/seclists/Discovery/Web-Content/common.txt \
--hc 404 -u "http://IP:PORT/get.php?x=FUZZ"
```

**Command Explanation:**

- `-w` = Specifies the wordlist.
- `--hc 404` = Hides responses with HTTP status code 404.
- `-u` = Specifies the target URL.
- `FUZZ` = Position where each wordlist entry is inserted.

### 6.2 POST Request Fuzzing with FFUF

**Definition:** A POST request sends information inside the HTTP request body instead of placing it directly in the URL.

**Example Command:**

```bash
ffuf -u http://154.57.164.75:40276/post.php \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "y=FUZZ" \
-w /usr/share/seclists/Discovery/Web-Content/common.txt \
-mc 200 -v
```

**Command Explanation:**

- `-u` = Specifies the target URL.
- `-X POST` = Uses the POST HTTP method.
- `-H` = Adds an HTTP header.
- `Content-Type` = Specifies the format of the request body.
- `-d` = Sends data in the request body.
- `y=FUZZ` = Fuzzes the value of parameter `y`.
- `-w` = Specifies the wordlist.
- `-mc 200` = Matches HTTP status code 200.
- `-v` = Enables verbose output.

**Important Difference:**

| GET Request | POST Request |
|---|---|
| Parameters are commonly placed in the URL. | Data is commonly placed in the request body. |
| Uses URL query strings. | Uses request body data. |
| Example: `?x=value` | Example: `x=value` in the body. |

---

## 7. Web APIs

### 7.1 Discovering REST Endpoints and Parameters

**Definition:** REST API endpoint discovery is the process of identifying available API URLs and their parameters.

There are several methods to discover REST API endpoints and parameters.

**1. API Documentation**

Official API documentation is one of the most reliable sources for understanding an API.

It may include:

- Available endpoints.
- Supported parameters.
- Expected request and response formats.
- Example requests.
- Authentication requirements.

Common API documentation specifications include:

- Swagger / OpenAPI.
- RAML.

**2. Network Traffic Analysis**

Network traffic analysis helps us understand how an application communicates with its API.

Tools Used:

- Burp Suite.
- Browser Developer Tools.

By examining HTTP requests and responses, we can identify:

- API endpoints.
- Parameter names.
- Request methods.
- Data formats.
- Response structures.

**3. Parameter Name Fuzzing**

Parameter name fuzzing is a technique used to discover hidden or undocumented API parameters.

Tools Used:

- FFUF.
- Wfuzz.

Wordlists can be used to test possible parameter names in authorized testing environments.

---

## 8. Discovering SOAP Endpoints and Parameters

**Definition:** SOAP (Simple Object Access Protocol) is a messaging protocol used for communication between applications, commonly using XML-based messages.

There are several methods to discover SOAP API endpoints and parameters.

### 8.1 WSDL Analysis

**Definition:** WSDL (Web Services Description Language) is an XML-based description of a web service.

It is one of the most valuable resources for understanding a SOAP API.

**WSDL Describes:**

- Available operations (endpoints).
- Input parameters for each operation.
- Output parameters and response message types.
- Data types used by parameters.
- The location (URL) of the SOAP endpoint.

WSDL files can be analyzed manually or with tools designed to parse and visualize their structures.

### 8.2 Network Traffic Analysis

Network traffic analysis helps us understand how SOAP clients communicate with servers.

**Tools Used:**
- Wireshark.
- tcpdump.

By examining SOAP requests and responses, we can identify:

- SOAP message structures.
- Available operations.
- Parameters.
- Data formats.

### 8.3 Fuzzing Parameter Names and Values

SOAP APIs generally follow a defined structure, but fuzzing can help identify hidden or undocumented operations and parameters.

It can also test how the server handles unexpected or malformed values inside SOAP requests.

---

## 9. Discovering GraphQL Queries and Mutations

**Definition:** GraphQL is an API query language that allows clients to request specific data from a server.

GraphQL mainly uses Queries and Mutations.

- **Query:** Used to retrieve data.
- **Mutation:** Used to create, update, or delete data.

### Methods of Discovering GraphQL Queries and Mutations

**1. Introspection**

**Definition:** GraphQL introspection is a feature that allows clients to retrieve information about the GraphQL API schema.

It can reveal:

- Available types.
- Fields.
- Queries.
- Mutations.
- Arguments.

Tools and IDEs can use this information to provide documentation and query suggestions.

**2. API Documentation**

Well-documented GraphQL APIs may provide information about:

- Available queries.
- Available mutations.
- Input arguments.
- Expected data structures.
- Example requests.

**Tools Used:**
- GraphiQL.
- GraphQL Playground.

**3. Network Traffic Analysis**

By analyzing GraphQL requests and responses, we can understand how the application communicates with its GraphQL endpoint.

This helps identify:

- Query structures.
- Mutation structures.
- Parameters and arguments.
- Response formats.
- Types of data returned.

---

## 10. API Fuzzing

### 10.1 Why Fuzz APIs?

**Definition:** API fuzzing is a testing technique where unexpected, invalid, or unusual data is sent to API endpoints to identify weaknesses and observe how the API responds.

### Benefits of API Fuzzing

**1. Uncovering Hidden Vulnerabilities**

APIs may contain undocumented endpoints and parameters. Fuzzing can help discover additional attack surfaces.

**2. Testing Robustness**

API fuzzing checks whether an API can handle unexpected or malformed inputs without crashing or exposing sensitive information.

**3. Automating Security Testing**

Manually testing every possible input combination is difficult. Fuzzing automates much of this testing process.

**4. Simulating Real-World Attacks**

Fuzzing helps identify potential security weaknesses before malicious actors can exploit them.

---

## 11. Types of API Fuzzing

There are three primary types of API fuzzing.

### 11.1 Parameter Fuzzing

**Definition:** Parameter fuzzing focuses on systematically testing different values of API parameters.

It includes:

- Query Parameters: Values added to the API endpoint URL.
- HTTP Headers: Metadata sent with an HTTP request.
- Request Body: Data sent inside the HTTP request body.

By sending unexpected or invalid values, parameter fuzzing can help discover weaknesses such as:

- SQL Injection.
- Command Injection.
- Cross-Site Scripting (XSS).
- Parameter Tampering.

### 11.2 Data Format Fuzzing

**Definition:** Data format fuzzing focuses on testing the structure, content, and encoding of data formats used by APIs.

APIs commonly exchange structured data such as:

- JSON.
- XML.

By changing the structure or content of these formats, fuzzing can help discover:

- Parsing Errors.
- Buffer Overflows.
- Improper Handling of Special Characters.
- Data Validation Problems.

### 11.3 Sequence Fuzzing

**Definition:** Sequence fuzzing tests how an API behaves when multiple requests are sent in different orders or sequences.

Some APIs depend on the order and timing of requests. Sequence fuzzing helps identify weaknesses in application logic and state management.

**Potential Issues:**
- Race Conditions.
- Insecure Direct Object References (IDOR).
- Authorization Bypass.

By changing the order, timing, or parameters of API requests, testers can identify unexpected API behavior.

---

## 12. API Fuzzing Using webfuzz_api

**Definition:** `webfuzz_api` is the API fuzzing tool used in this learning exercise to test API endpoints.

### Basic Command

```bash
python3 api_fuzzer.py http://IP:PORT
```

### Example: HTB Lab

```bash
python3 api_fuzzer.py http://154.57.164.66:34421/api \
--wordlist /usr/share/seclists/Discovery/Web-Content/common.txt \
--rate-limit 10 \
--headers '{"Content-Type": "application/json"}' \
--timeout 5 \
--output results.txt
```

**Command Explanation:**

| Option | Meaning |
|---|---|
| `python3` | Runs the script using Python 3. |
| `api_fuzzer.py` | API fuzzing script. |
| Target URL | Specifies the API endpoint. |
| `--wordlist` | Specifies the wordlist. |
| `--rate-limit` | Limits the request rate. |
| `--headers` | Adds HTTP headers. |
| `--timeout` | Sets the request timeout. |
| `--output` | Saves results to a file. |

---

## 13. Quick Revision

| Topic | Simple Definition |
|---|---|
| Fuzzing | Sending unusual inputs to discover unexpected behavior. |
| Brute-Forcing | Trying many possible values to find a match. |
| Directory Fuzzing | Discovering hidden directories and files. |
| File Fuzzing | Searching for files with different names and extensions. |
| Recursive Fuzzing | Automatically searching inside discovered directories. |
| Parameter Fuzzing | Testing different parameter names and values. |
| GET Request | Sends parameters commonly through the URL. |
| POST Request | Sends data commonly through the request body. |
| REST API | An API architecture that commonly uses HTTP methods and resources. |
| SOAP | A messaging protocol commonly using XML. |
| WSDL | An XML document describing a SOAP web service. |
| GraphQL | An API query language for requesting specific data. |
| Query | Retrieves data in GraphQL. |
| Mutation | Changes data in GraphQL. |
| API Fuzzing | Testing API endpoints with unexpected inputs. |
| Parameter Fuzzing | Testing API parameter values. |
| Data Format Fuzzing | Testing JSON, XML, and other data structures. |
| Sequence Fuzzing | Testing different sequences of API requests. |

---

## 14. Important Learning Points

- Fuzzing helps discover unexpected application behavior and potential vulnerabilities.
- Directory fuzzing helps discover hidden web resources.
- File fuzzing helps identify files with different extensions.
- Recursive fuzzing explores nested directories automatically.
- Parameter fuzzing helps discover and test HTTP parameters.
- GET and POST requests carry data in different parts of an HTTP request.
- REST, SOAP, and GraphQL APIs have different structures and discovery methods.
- WSDL is important for understanding SOAP APIs.
- GraphQL introspection can reveal API schema information.
- API fuzzing has three primary types: Parameter Fuzzing, Data Format Fuzzing, and Sequence Fuzzing.

**Practice Environment:** Use these techniques only in authorized HTB labs, CTF environments, or systems where you have explicit permission to perform security testing.
