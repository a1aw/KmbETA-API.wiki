A quick start on using the API. It is quite easy to fetch the ETA with a few steps!

Firstly, import necessary imports.

```java
import com.mob41.kmbeta.api.ArrivalManager; //The most important thing to import
import com.mob41.kmbeta.exception.CouldNotLoadDatabaseException; //Error handling if the database cannot be loaded.
import com.mob41.kmbeta.exception.InvalidArrivalTargetException; //Error handling if the specified details are wrong, invalid
```

Secondly, we can specifiy our route and bus stop to fetch ETA data.

```java
//Setup which bus stop you want to fetch arrival time.
final String busno = "2A";
final String stopcode = "LO02T10000";
final String stopname = "LOK WAH BUS TERMINUS";
final int bound = 1;
```

Thirdly, tell this to the parameters and create a instance of ```ArrivalManager```.

```java
//Hook the variables to the parameters, create a instance
ArrivalManager arr = new ArrivalManager(busno, stopcode, bound, ArrivalManager.ENGLISH_LANG);
```

This will also load the database itself, as the database memory of the ```ArrivalManager``` is ```null```.
And, will also fetch data (such as, data feed server time and ETA data) automatically.

If you want to fetch new data after creating the instance, you can do it manually by:

```java
arr.fetchNewData();
```

Fourthly, we can simply print out the data we fetched. Now we're done!

```java
//Print out the data
System.out.println("Arrival status at " + stopname + " is " + arr.getArrivalTimeRemaining_Formatted());
System.out.println("Stopname: " + stopname);
System.out.println("Stopcode:" + stopcode);
```

Here's the full example:

```java
import com.mob41.kmbeta.api.ArrivalManager;
import com.mob41.kmbeta.exception.CouldNotLoadDatabaseException;
import com.mob41.kmbeta.exception.InvalidArrivalTargetException;

public class GetArrival {
	
	public static void main(String[] args) throws InvalidArrivalTargetException, CouldNotLoadDatabaseException{
		//Setup which stop you want to fetch arrival time.
		final String busno = "2A";
		final String stopcode = "LO02T10000";
		final String stopname = "LOK WAH BUS TERMINUS";
		final int bound = 1;
		
		//Hook the variables to the parameters, create a instance
		ArrivalManager arr = new ArrivalManager(busno, stopcode, bound, ArrivalManager.ENGLISH_LANG);
		
		//Tell the manager to fetch new data
		arr.fetchNewData(); //This also run getServerTime()
		
		//Print out the data
		System.out.println("Arrival status at " + stopname + " is " + arr.getArrivalTimeRemaining_Formatted());
		System.out.println("Stopname: " + stopname);
		System.out.println("Stopcode:" + stopcode);
	}
}
```