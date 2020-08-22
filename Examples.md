# HTML source code
![Image](https://i.imgur.com/8auydix.png)



# Example for the implicit and explicit wait methods:

```
import java.util.List;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import io.github.sukgu.Shadow;

public class ShadowTest {

	public static void main(String[] args) {
		WebDriver driver = new ChromeDriver();
		Shadow shadow = null; 
		driver.navigate().to("https://www.virustotal.com/gui/home/upload");
		shadow = new Shadow(driver);
		try {
			//if you want to use implicit wait
			shadow.setImplicitWait(10); //will wait for 10 secs.
			shadow.setExplicitWait(10,5); //will wait for maximum 10 secs and will check after every 5 secs.
		} catch (Exception e) {
			e.printStackTrace();
		}
		WebElement element = shadow.findElement("vt-virustotal-app>div#mainContent>vt-ui-button[data-route='url']");
		System.out.println(element.getText());
		
		List<WebElement> ele = shadow.findElements("vt-virustotal-app>div#mainContent>vt-ui-button[data-route='url']");
		System.out.println(ele);
	}
}
```