#### [Monitoring Sessions](https://docs.oracle.com/cd/E17781_01/server.112/e18804/monitoring.htm#ADMQS244)

You can use SQL Developer to monitor the current database sessions. This enables you to determine the users who are currently logged in to the database and what applications they are running.

You can also kill a session—to cause it to be disconnected and its resources to be relinquished.

> Viewing Sessions: In SQL Developer, click Tools, then Monitor Sessions.

![](https://docs.oracle.com/cd/E17781_01/server.112/e18804/img/monitor_sessions.jpg)

> Killing (Terminating) a Session: Right-click in any row in the display, and explore the options available as shown in the context menu commands, which include Trace Session, Kill Session, and Find/Highlight

#### Monitoring Long Operations (Active Sessions)

The Active Sessions report in SQL Developer lists active sessions and include the current "up time" for each, which you can check to see if any are running much longer than you would expect.

> In SQL Developer, click the Reports navigator tab, and expand the hierarchy as follows: All Reports, then Data Dictionary Reports, then Database Administration, then Sessions. Under Sessions, select Active Sessions.

```sql
-- UP-Time
select inst_id,program,module,event,SQL_ID,machine, 
  lpad(to_char(trunc(24*(sysdate-s.logon_time))) || to_char(trunc(sysdate) + (sysdate-s.logon_time), ':MI:SS'), 10, ' ') AS UP_time
  from gv$session s where type!='BACKGROUND' and status='ACTIVE' and sql_id is not null;
  
select *  from gv$session s where status='ACTIVE' and sql_id is not null;
```

```java
package com.java.oracle;

import java.sql.SQLException;

import javax.jms.ExceptionListener;
import javax.jms.JMSException;
import javax.jms.Message;
import javax.jms.Queue;
import javax.jms.QueueConnection;
import javax.jms.QueueConnectionFactory;
import javax.jms.QueueReceiver;
import javax.jms.QueueSession;
import javax.jms.Session;
import javax.jms.TextMessage;

import oracle.jdbc.driver.OracleDriver;
import oracle.jdbc.pool.OracleDataSource;
import oracle.jms.AQjmsAdtMessage;
import oracle.jms.AQjmsFactory;
import oracle.jms.AQjmsSession;

/**
 * https://docs.oracle.com/cd/B28359_01/server.111/b28420/jm_opers.htm#sthref1609
 * https://github.com/Yash-777/oracle-aq-samples/blob/master/java/oracle-aq-jms-api/src/com/sachinhandiekar/oracle/aq/JMSAQTest.java
 */
public class OracleQueueConnection {
	
	/* 
db1.name=NEON2Q
db1.sequencenr=1
db1.visible=true
db1.type=database/oracle
db1.host=sl02441
db1.port=1525
db1.dbname=NEON2Q
db1.sid=neon30
db1.jdbc.url=jdbc:oracle:thin:@
db1.jdbc.driver=oracle.jdbc.driver.OracleDriver
db1.schema=V3.0
db1.techuser=neon30
db1.techpwd=frumL$-w99$4
	 */
	// datastorages.properties
	static String DBHost_ServerName = "sl02441", DBPort = "1525", DBName = "NEON2Q", DB_Sid = "neon30",
			DBQueueName = "AQ_EVENT_QUE", DBQueueTable = "AQ_EVENT_TBL",
			DB_User = "neon30", DB_Password = "frumL$-w99$4", DB_Driver = "thin", DB_Protocol = "tcp";
	
	static String username="neon30", password="frumL$-w99$4", url="jdbc:oracle:thin:@sl02441:1524:NEON2Q";
	static String connectionString = 
"jdbc:oracle:thin:@(DESCRIPTION=(ENABLE=BROKEN)(ADDRESS=(PROTOCOL=tcp)(PORT=1524)(HOST=sl02441))(CONNECT_DATA=(SID=NEON2Q)))";
			
	// JMS Config Start
	public static QueueConnectionFactory queueConnFact;
	public static QueueConnection queueConn;
	public static QueueSession queueSession;
	public static QueueReceiver queueReceiver;
	
	public static void main(String[] args) {
		try {
			createQueueConnection();
			
			// https://examples.javacodegeeks.com/enterprise-java/jms/jms-client-example/
			// class ConsumerMessageListener implements MessageListener
			// this implements javax.jms.MessageListener @override onMessage(Message msg) - receiveEvents();
			// queueReceiver.setMessageListener(this);
			for (int i = 0; i < 5; i++) {
				System.out.println("Enter something to quit browser...");
					System.in.read();
					System.in.read();
				try {
					receiveEvents();
				} catch (Exception e) {
					e.printStackTrace();
				}
			}
			
			closeConnections();
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	public static void createQueueConnection() throws SQLException {
		OracleDriver driverClassName = new oracle.jdbc.driver.OracleDriver();
		java.sql.DriverManager.registerDriver(driverClassName);
			
		Queue queue;
		try
		{
			int port = Integer.parseInt(DBPort);
			// qc_fact = AQjmsFactory.getQueueConnectionFactory(host, ora_sid, port, driver);
			queueConnFact = AQjmsFactory.getQueueConnectionFactory(DBHost_ServerName, DBName, port, DB_Driver);
			
			queueConn = queueConnFact.createQueueConnection(DB_User, DB_Password);
			queueConn.setExceptionListener(new ExceptionListener() {
	            public void onException(JMSException exception) {
	               System.out.println("ExceptionListener triggered: " + exception.getMessage());
	                try {
	                    // Thread.sleep(5000); // Wait 5 seconds (JMS server restarted?)
	                	System.out.println("restartJSMConnection...");
	                    createQueueConnection();
	                } catch (Exception e) {
	                	System.out.println("Error pausing thread" + e.getMessage());
	                }
	            }
	        });
			
			queueConn.start();
			
			System.out.println("Queue Connection : "+ queueConn);
			queueSession = queueConn.createQueueSession(false, Session.AUTO_ACKNOWLEDGE);
			queue = ((AQjmsSession) queueSession).getQueue(DB_Sid, DBQueueName);
			
			System.out.println("ClassName :" + queue.getClass());
			System.out.println("DbName : " + queue.getQueueName());
			
			AQ_EVENT_OBJ dbTable_Mapping_Pojo = new AQ_EVENT_OBJ(false);
			//ORADataFactory xmlData = XMLType.getORADataFactory();
			
			//((AQjmsDestination) queue).start(queueSession, true, true);
			queueReceiver = ((AQjmsSession) queueSession).createReceiver(queue, dbTable_Mapping_Pojo);
			
		} catch (Exception e) {
			System.out.println("Error while creating queue connection"+ e);
		}
	}
	public static void receiveEvents() {
		//SERVER: queueReceiver.setMessageListener((EventQueueController) obj); // MessageListener.onMessage(Message msg)
		try {
			javax.jms.Message message = queueReceiver.receive();
			// receiveNoWait
			System.out.println("javax.jms.Message : "+ message);
			getMessageData(message);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	public static void closeConnections() {
		try {
			queueSession.close();
			queueConn.close();
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	public static void getMessageData(Message msg) throws JMSException, SQLException {
		if (msg == null) {
			System.out.println("no messages");
		}
		/*else if (msg instanceof oracle.xdb.XMLType) {
			oracle.xdb.XMLType xmlMessage = (oracle.xdb.XMLType) ((AQjmsAdtMessage) msg).getAdtPayload();
			System.out.println("Message Dequeued ==> " + xmlMessage.getStringVal());
		}*/
		else if (msg instanceof TextMessage) {
			String msgText = ((TextMessage) msg).getText();
			System.out.println("TextMessage : " + msgText);
		}
		else if (msg instanceof AQjmsAdtMessage) {
			AQ_EVENT_OBJ messageData = (AQ_EVENT_OBJ) ((AQjmsAdtMessage) msg).getAdtPayload();
			String msgText = messageData.toString();
			
			String eventtopic = messageData.getEventtopic();
			System.out.println("EventTopic: " + eventtopic + ", Message: "+msgText);
		}
		else {
			String msgText = msg.toString();
			System.out.println("Msg : " + msgText);
		}
	}
	
	public static void createQueueConnection(Object obj) throws SQLException {
		
	}
	public static OracleDataSource getOracleDataSource() throws SQLException {
		OracleDataSource ds = new OracleDataSource();
		ds.setDriverType( DB_Driver );
		ds.setServerName( DBHost_ServerName );
		ds.setPortNumber( Integer.parseInt(DBPort) );
		ds.setDatabaseName( DB_Sid ); // sid, xe
		ds.setUser( DB_User );
		ds.setPassword( DB_Password );

		return ds;
	}
}
```

```
/*
select * from aq_event_tbl;  --  1(SET) Green, 0(Reset) Red
begin
pa_aq_event.aq_event_in('TEST_DUMMY', 1, '', 1, 0);
end;
/
```

```xml
<!-- Java Message Service: https://mvnrepository.com/artifact/javax.jms/jms
https://community.oracle.com/thread/3994924
https://github.com/ceharris/oracle-aq-demo/blob/master/pom.xml
https://docs.oracle.com/cd/B10500_01/appdev.920/a96587/apexampl.htm#59717
https://stackoverflow.com/questions/5576415/jms-topic-vs-queues -->

<dependency>
	<groupId>javax.jms</groupId>
	<artifactId>jms</artifactId>
	<version>1.1</version>
</dependency>
<!-- https://mvnrepository.com/artifact/javax.transaction/javax.transaction-api
https://stackoverflow.com/a/49112022/5081877 -->
<dependency>
    <groupId>javax.transaction</groupId>
    <artifactId>javax.transaction-api</artifactId>
    <version>1.2</version>
</dependency>
```