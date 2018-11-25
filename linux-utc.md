- Set UTC 
  ```
  [root@xx]# date
  [root@xx]# ln -sf /usr/share/zoneinfo/UTC /etc/localtime
  [root@xx]# date
  ```

- Java Code Test
  ```java
  import java.time.Instant;
  import java.util.Date;
  import org.apache.commons.lang3.time.DateFormatUtils;
  import java.util.TimeZone;

  public class Main{
      private static final String DATE_FORMAT = "yyyyMMddHHmmss";
      private static final TimeZone TIME_ZONE = TimeZone.getTimeZone("GMT+08:00");
      public static void main(String[] args) {
          Date now = new Date();
          System.out.println("now==>" + new Date());
          String TIME_ZONE_8 = DateFormatUtils.format(now, DATE_FORMAT, TIME_ZONE);
          System.out.println("TIME_ZONE_8==>" + TIME_ZONE_8);
          String TIME_ZONE_0 = DateFormatUtils.format(now, DATE_FORMAT);
          System.out.println("TIME_ZONE_0==>" + TIME_ZONE_0);
      }
  }
  ```

- linux:
  ```
  javac -cp .:/usr/local/temp/javatest/commons-lang3-3.7.jar Main.java
  java -cp .:/usr/local/temp/javatest/commons-lang3-3.7.jar Main
  ```

- Windows:
  ```
  javac -cp .;d:\usr\local\temp\javatest\commons-lang3-3.7.jar Main.java
  java -cp .;\usr\local\temp\javatest\commons-lang3-3.7.jar Main
  ```

- Result
  ```
  now==>Sun Nov 25 04:11:43 UTC 2018
  TIME_ZONE_8==>20181125121143
  TIME_ZONE_0==>20181125041143
  ```