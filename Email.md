## Email Processing Class

This virtual sensor implements an Email notification system for GSN.

Parameters:
 * _receiver-email_ Email address of the recipient
 * _sender-email_ Email address of the sender
 * _mail-server_ URL for the email (SMTP) server
 * _subject_ Subject of the email
 * _message_ Email message

```xml
   <processing-class>
      <class-name>gsn.vsensor.EmailVirtualSensor</class-name>
      <init-params>
         <param name="receiver−email">john.connor@gmail.com</param>
         <param name="sender−email">admin@sensorinternet.com</param>
         <param name="mail−server">smtp.gmail.com</param>
         <param name="subject">Abnormal Temperature Detected</param>
         <param name="MESSAGE">Sensor 114 has a value of 100 C.</param>
      </init-params>
      ...
   </processing-class>
   ...
   <streams>
      <stream name="...">
         ...
      </stream>
      ...
   </streams>
```