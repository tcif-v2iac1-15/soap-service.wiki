# Opzetten van een SOAP-service
Deze tutorial maakt inzichtelijk hoe je een SOAP webservice kan opzetten. Er wordt contract first gewerkt. Elke stap in onderstaande tutorial kan met een `git checkout step-?` bekeken worden.

## Technologiën:
* Maven 3
* JAXWS
* JAXB

## Vooraf installeren:
* Maven 3 command line
* JDK Java 8
* GIT

## Stap-1 Opzetten Maven web project vanaf scratch.
Ga naar je workspace open daar een cmd venster. Ga een Maven project maken op basis van een zg. archetype. Het commando `mvn archetype:generate` maakt een nieuw Maven project aan in je workspace. Vul ook de relevante parameters in `groupId`, `artifactId` en `archetypeArtifactId`.

    mvn archetype:generate -DgroupId=nl.hu.iac.soap -DartifactId=soap_berend -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false

Importeer binnen je favoriete IDE (IntelliJ, Eclipse) het project als een Maven project.

***
Als bovenstaande niet lukt clone:

    git clone --branch step-1 https://github.com/tcif-v2iac1-15/soap-service.git

checkout in directory:

    git checkout step-1

## Stap-2 Dependencies
Zorg dat je in de Maven pom.xml de juiste dependencies staan. 
* servlet-api (de Servlet api)
* jaxws-rt (de SOAP Webservice runtime implementatie)

Configuratie deel in de pom.xml:

    <dependency>
    	<groupId>javax.servlet</groupId>
    	<artifactId>servlet-api</artifactId>
    	<version>2.5</version>
    	<scope>provided</scope>
    </dependency>
    <dependency>
    	<groupId>com.sun.xml.ws</groupId>
    	<artifactId>jaxws-rt</artifactId>
    	<version>2.2.8</version>
    </dependency>

In de pom.xml moet je ook aangeven met welke versie van Java je werkt. Dat kan je doen via een Maven plugin. Dit xml element plaats je binnen `<build><plugins>`.

    <plugin>
    	<groupId>org.apache.maven.plugins</groupId>
    	<artifactId>maven-compiler-plugin</artifactId>
    	<version>3.5.1</version>
    	<configuration>
    		<source>1.8</source>
     		<target>1.8</target>
    	</configuration>
    </plugin>
Als je de `pom.xml` hebt aangepast moet je misschien binnen je IDE een maven `update project` uitvoeren.

***
Als bovenstaande niet lukt checkout:

    git checkout step-2

## Stap-3 WSDL en XSD
Maak een folder aan in de directory `src/main/webapp/WEB-INF` met de naam `wsdl`. Plaats in deze folder de `wsdl` en `xsd` bestanden.

powerservice.wsdl

    <?xml version="1.0" encoding="UTF-8"?>
    <wsdl:definitions 
    	name="PowerService"
    	xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
    	xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
    	xmlns:http="http://schemas.xmlsoap.org/wsdl/http/"
    	xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    	xmlns:req="http://nl.hu.iac/powerservice/request"
    	xmlns:rsp="http://nl.hu.iac/powerservice/response"
    	xmlns:flt="http://nl.hu.iac/powerservice/fault"
    	xmlns="http://nl.hu.iac/powerservice/"
    	targetNamespace="http://nl.hu.iac/powerservice/">
    	<wsdl:types>
    		<xsd:schema>
    			<xsd:import namespace="http://nl.hu.iac/powerservice/request"
    				schemaLocation="request.xsd"/>
    			<xsd:import namespace="http://nl.hu.iac/powerservice/response"
    				schemaLocation="response.xsd"/>
    			<xsd:import namespace="http://nl.hu.iac/powerservice/fault"
    				schemaLocation="fault.xsd"/>
    		</xsd:schema>
    	</wsdl:types>
    	<wsdl:message name="request">
    		<wsdl:part name="request" element="req:powerRequest"/>
    	</wsdl:message>
    	<wsdl:message name="response">
    		<wsdl:part name="response" element="rsp:powerResponse"/>
    	</wsdl:message>
    	<wsdl:message name="fault">
    		<wsdl:part name="fault" element="flt:powerFault"/>
    	</wsdl:message>
    	<wsdl:portType name="powerServiceInterface">
    		<wsdl:operation name="calculatePower">
    			<wsdl:input message="request"/>
    			<wsdl:output message="response"/>
    			<wsdl:fault name="fault" message="fault"/>
    		</wsdl:operation>
    	</wsdl:portType>
    	<wsdl:binding name="powerServiceBinding" type="powerServiceInterface">
    		<soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
    		<wsdl:operation name="calculatePower">
    			<soap:operation soapAction="" style="document"/>
    			<wsdl:input>
    				<soap:body use="literal"/>
    			</wsdl:input>
    			<wsdl:output>
    				<soap:body use="literal"/>
    			</wsdl:output>
    			<wsdl:fault name="fault">
    				<soap:fault name="fault" use="literal"/>
    			</wsdl:fault>
    		</wsdl:operation>
    	</wsdl:binding>
    	<wsdl:service name="powerServiceService">
    		<wsdl:port name="WS-Port" binding="powerServiceBinding">
    			<soap:address location="http://localhost:8080/soap-service/soap"/>
    		</wsdl:port>
    	</wsdl:service>
    </wsdl:definitions>

request.xsd

    <?xml version="1.0" encoding="UTF-8"?>
    <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns="http://nl.hu.iac/powerservice/request"
    	xmlns:pow="http://nl.hu.iac/powerservice/powerTypes"
    	elementFormDefault="qualified" targetNamespace="http://nl.hu.iac/powerservice/request">
    
    	<!-- root element -->
    	<xs:element name="powerRequest">
    		<xs:complexType>
    			<xs:sequence>
    				<xs:element name="x" type="xs:positiveInteger" />
    				<xs:element name="power" type="xs:positiveInteger" />
    			</xs:sequence>
    		</xs:complexType>
    
    	</xs:element>
    </xs:schema>

response.xsd

    <?xml version="1.0" encoding="UTF-8"?>
    <schema xmlns="http://www.w3.org/2001/XMLSchema" 
    	xmlns:tns="http://nl.hu.iac/powerservice/response" 
    	elementFormDefault="qualified" 
    	targetNamespace="http://nl.hu.iac/powerservice/response">
    	<element name="powerResponse">
    		<complexType>
    			<sequence>
    				<element name="result" type="positiveInteger"/>
    			</sequence>
    		</complexType>
    	</element>
    </schema>

fault.xsd

    <?xml version="1.0" encoding="UTF-8"?>
    <schema xmlns="http://www.w3.org/2001/XMLSchema" 
    	xmlns:tns="http://nl.hu.iac/powerservice/fault" 
    	elementFormDefault="qualified" 
    	targetNamespace="http://nl.hu.iac/powerservice/fault">
    	<element name="powerFault">
    		<complexType>
    			<annotation>
    					<documentation>message is niet voor de gebruiker, kan ook null zijn</documentation>
    				</annotation>
    			<sequence>
    				<element name="errorCode" nillable="false" type="short"/>
    
    				<element maxOccurs="1" minOccurs="0" name="message" type="string"/>
    			</sequence>
    		</complexType>
    	</element> 
    </schema>

Op basis van deze bestanden, het contract, gaan we een interface en data klassen genereren met `JAXB` en `JAXWS`. De opdracht om dit te doen laten we door Maven uitvoeren. Hiervoor hebben we een Maven plugin nodig, de `jaxws-maven-plugin'. Gebruik onderstaande Maven configuratie als inpiratie.

    <plugin>
    	<groupId>org.jvnet.jax-ws-commons</groupId>
    	<artifactId>jaxws-maven-plugin</artifactId>
    	<version>2.1</version>
    	<executions>
    		<execution>
    			<id>wsimport-from-jdk</id>
    			<goals>
    				<goal>wsimport</goal>
    			</goals>
    			<configuration>
    				<!--wsdls file directory -->
    				<wsdlDirectory>src/main/webapp/WEB-INF/wsdl/</wsdlDirectory>
    				<!-- which wsdl file -->
    				<wsdlFiles>
    					<wsdlFile>powerservice.wsdl</wsdlFile>
    				</wsdlFiles>
    				<!-- Keep generated files -->
    				<keep>true</keep>
    				<!-- Package name -->
    				<packageName>nl.hu.iac.soap.wsinterface</packageName>
    				<!-- generated source files destination -->
    				<sourceDestDir>target/generated</sourceDestDir>
    			</configuration>
    		</execution>
    	</executions>
    </plugin>

Standaard wordt deze plugin gekoppeld aan de `generate-source` binnen Maven. Als de opdracht

   mvn clean install

gegeven wordt de broncode gebouwd en de source gegenereerd. Deze code komt dan terecht in `target/generated`. Zorg dat dit ook een source folder wordt, dan is het package `nl.hu.iac.soap.wsinterface` zichtbaar binnen de applicatie.

***
Als bovenstaande niet lukt checkout:

    git checkout step-3

## Stap-4 Implementeren ServiceInterface en Servlets configureren
Maak nu een source folder aan `src/main/java` in je IDE. De IDE zal dit gelijk herkennen als een source folder (conventie). Daarna maak je hierin een package `nl.hu.iac.soap.impl` aan. In dit package maak je een klasse aan (`PowerServiceImpl`) op basis van bijvoorbeeld `PowerServiceInterface` en implementeer de methode.

Deze implementatie moet je nog met JAX-WS annotaties annoteren.
Op class level:
    @WebService(endpointInterface = "nl.hu.iac.soap.wsinterface.PowerServiceInterface")

In de `web.xml` moet geconfigureerd worden op welke URL geluisterd moet worden om de opdracht door te geven aan de SOAP servlet. Onderstaande code is hiervan een voorbeeld.

    <servlet-mapping>
    	<servlet-name>jaxws-servlet</servlet-name>
    	<url-pattern>/soap</url-pattern>
    </servlet-mapping>

Verder moet de koppeling met de SOAP servlet (`WSServlet`) gemaakt moet worden.

    <listener>
    	<listener-class>com.sun.xml.ws.transport.http.servlet.WSServletContextListener</listener-class>
    </listener>
    <servlet>
    	<servlet-name>jaxws-servlet</servlet-name>
    	<display-name>The JAX-WS servlet</display-name>
    	<description>JAX-WS endpoint</description>
    	<servlet-class>com.sun.xml.ws.transport.http.servlet.WSServlet</servlet-class>
    </servlet>

Daarnaast moet je ook aangegeven worden welke SEI (Service Endpoint Implementation) gebruikt moet worden, dit doe je in `sun-jaxws.xml`. Deze xml plaats je naast je web.xml in de WEB-INF map. Hieronder is een voorbeeld opgenomen:

    <?xml version="1.0" encoding="UTF-8"?>
    <endpoints
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    	xsi:schemaLocation="http://java.sun.com/xml/ns/jax-ws/ri/runtime
    	 	http://docs.oracle.com/cd/E17802_01/webservices/webservices/docs/2.0/jaxws/sun-jaxws.xsd"
    	xmlns="http://java.sun.com/xml/ns/jax-ws/ri/runtime" version="2.0">
    	<endpoint name="power" implementation="nl.hu.iac.soap.impl.PowerServiceImpl" url-pattern="/soap" />
    </endpoints>

***
Als bovenstaande niet lukt checkout:

    git checkout step-4

## Stap-5 Deployen
Je kan de service binnen je IDE deployen, hiervoor wordt ondersteuning geleverd door de IDE. Als je wilt deployen naar een Tomcat instantie kan je de Maven Tomcat plugin gebruiken 'tomcat7-maven-plugin`. 

    <plugin>
    	<groupId>org.apache.tomcat.maven</groupId>
    	<artifactId>tomcat7-maven-plugin</artifactId>
    	<version>2.2</version>
    	<configuration>
    		<server>tomcatappserver</server>
    		<url>http://localhost:8080/manager/text</url>
    		<username>tomcat</username>
    		<password>tomcat</password>
    	</configuration>
    </plugin>

Let op dat de username en password geaccepteerd wordt door Tomcat. Het bestand `tomcat-users.xml` bevat de gebruikers-authenticaties en -autorisaties (`{tomcat_home}/conf`). Het volgende stukje xml kan je toe voegen om de tomcat user toegang te verlenen.

    <role rolename="manager-gui"/>
    <role rolename="manager-status"/>
    <role rolename="manager-jmx"/>
    <role rolename="manager-script"/>
    <user username="tomcat" password="tomcat" roles="manager-script,manager-gui,manager- jmx"/>

Met het Maven commando kan je een war file deployen op een tomcat server.

    mvn tomcat7:deploy

Of als de war er al staat.

    mvn tomcat7:redeploy

***
Als bovenstaande niet lukt checkout:

    git checkout step-5

## Stap-6 Benaderen WSDL en end-point

Tomcat draait en de home page van de applicatie server is te benaderen op:

    http://localhost:8080/

Alle applicaties die op Tomcat draaien kan je zie op de pagina, jer moet dat inloggen met boven beschreven username (tomcat) en password (tomcat):

    http://localhost:8080/manager/html

Jouw zo juist gedeployde applicatie moet in de lijst staan. Je kan deze aanklikken, je komt dat op de index.html pagina in de directory:

    /powerservice/ws-producer/src/main/webapp

Via Tomcat wordt de pagina geserveerd op:

    http://localhost:8080/soap-service/

Het deel `soap-service` in bovenstaande URL is de naam van je project. Je kan nu het end-point opvragen

    http://localhost:8080/soap-service/soap

Het deel `soap` in bovenstaande URL is de naam van je 'servlet-mapping' in de 'web.xml'. Bovenstaand end-point kan je in SoapUI gebruiken om te testen.
