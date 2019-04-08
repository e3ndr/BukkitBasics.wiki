## Welcome to the BukkitBasics wiki!

***
Add your own land permission to the plugin (/home, /warp, etc)
```java
public class Example implements BukkitBasicsIntegrate {
	@Override
	public boolean LandPermission(Player player, Location loc) {
		if (condition) {
			return false;
		} else {
			return true;
		}
	}
}
// END OF CLASS
Integration.register("com.example.Integration.Example"); // throws ClassNotFoundException, NoSuchMethodException, SecurityException
```
Of course change your variables and check for "BukkitBasics"
By implementing this and adding your own conditions you can do special checks with your plugin, if a user runs /home on land that people should not be able to you can deny them by returning false.
***