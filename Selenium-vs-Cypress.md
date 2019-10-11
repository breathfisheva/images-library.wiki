## Architecture
### Selenium Basic Architecture
Separate to 3 parts , these 3 parts run different processes, they communicate through network.
![image](https://user-images.githubusercontent.com/24584325/66625718-05b36280-ec28-11e9-99d8-cbb8c42d3de3.png)

1. Test code, which is typically running in one process; 
2. The broser driver runs  in a custom addition process , which is outside of the browser and outside of the test code
3. The test code, webdriver and browser communicate through network.

### Cypress Basic Architecture