## 2.1 AutoComplete<br/><br/>
This task will give you 30 points if you fulfil all the main conditions above.<br/>
<i>Create a test with Selenium WebDriver which does the following:</i>
1. Navigates to https://demoqa.com/
2. Clicks on &quot;Widgets&quot;
3. Clicks on &quot;Auto Complete&quot;
4. Types &quot;Red&quot; in &quot;Multi color names&quot; input field
5. Clicks Enter
6. Types &quot;Re&quot; in &quot;Multi color names&quot; input filed
7. Asserts that only one option is shown - &quot;Green&quot;

## 2.2 Date Picker <br/><br/>
This task will give you 45 points if you fulfil all the conditions above.
You should implement three different tests with some shared steps. Doing this task, you should have in
mind the Don&#39;t Repeat Yourself principle in programming.
<br/>Shared steps:
1. Navigate to https://demoqa.com/
2. Click on &quot;Widgets&quot;
3. Click on &quot;Date Picker&quot;
4. Remove date from &quot;Select Date&quot;
5. Type RANDOM Date for 2020

### Sub tasks to assert:

<i>10 points for the following assert:</i>
<br/>The selected day has:
1.  Background: rgba(33, 107, 165, 1)
2.  Color: rgba(255, 255, 255, 1)

<i>15 points for the following assert:</i>
<br/>On hover the selected day has:
1. Background: rgba(29, 93, 144, 1)
2. Color: rgba(255, 255, 255, 1)

<i>20 points for the following assert:</i>
<br/>On hover any other than selected day has:
1. Background: rgba(240, 240, 240, 1)
2. Color: rgba(0, 0, 0, 1)