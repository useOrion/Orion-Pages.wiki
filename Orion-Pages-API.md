To use the Orion Pages API, you first of all need to have a valid account. Once you're signed in, navigate to https://editor.orionide.cf/api/ to retrieve your API key. (Everyone with an account has an API key by default)


Copy your API key from that page.

Now navigate to they website that you need to use the Orion Pages api on. 

You can use some code like this to create a basic IDE that let's you deploy to Orion Pages:

```HTML
<!--Copyright LavaCraftBedrock. All Rights Reserved.-->

<h5>Input HTML Code To Be Deployed To Orion Pages</h5>

<input id="text"></input>

<button id="deploy">Deploy</button>

<script>
    var deploy = document.getElementById("deploy").addEventListener('click', deployToPages)
    
    // Your API Key (Keep This Secret!)
    var apiKey = 'Your_API_Key'
    
    // A Username That You Would Like To Be Associated With The Deployed Site, This Could Be The End-User's Name Or Your Project's Name (Optional)
    var userName = 'user_name'
    
    function deployToPages() {
        var text = document.getElementById("text").value
        
        window.open('//pages.orionide.cf/view.html?uN=' + userName + '&code=' + text + '&uid=' + apiKey )
    }
</script>
```

[Preview The Snippet Above
](https://pages.orionide.cf/view.html?uN=LavaCraftBedrock&code=%3C!--Copyright%20LavaCraftBedrock.%20All%20Rights%20Reserved.--%3E%0A%0A%3Ch5%3EInput%20HTML%20Code%20To%20Be%20Deployed%20To%20Orion%20Pages%3C%2Fh5%3E%0A%0A%3Cinput%20id%3D%22text%22%3E%3C%2Finput%3E%0A%0A%3Cbutton%20id%3D%22deploy%22%3EDeploy%3C%2Fbutton%3E%0A%0A%3Cscript%3E%0A%20%20%20%20var%20deploy%20%3D%20document.getElementById(%22deploy%22).addEventListener(%27click%27%2C%20deployToPages)%0A%20%20%20%20%0A%20%20%20%20%2F%2F%20Your%20API%20Key%20(Keep%20This%20Secret!)%0A%20%20%20%20var%20apiKey%20%3D%20%27Your_API_Key%27%0A%20%20%20%20%0A%20%20%20%20%2F%2F%20A%20Username%20That%20You%20Would%20Like%20To%20Be%20Associated%20With%20The%20Deployed%20Site%2C%20This%20Could%20Be%20The%20End-User%27s%20Name%20Or%20Your%20Project%27s%20Name%20(Optional)%0A%20%20%20%20var%20userName%20%3D%20%27user_name%27%0A%20%20%20%20%0A%20%20%20%20function%20deployToPages()%20%7B%0A%20%20%20%20%20%20%20%20var%20text%20%3D%20document.getElementById(%22text%22).value%0A%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20window.open(%27%2F%2Fpages.orionide.cf%2Fview.html%3FuN%3D%27%20%2B%20userName%20%2B%20%27%26code%3D%27%20%2B%20text%20%2B%20%27%26uid%3D%27%20%2B%20apiKey%20)%0A%20%20%20%20%7D%0A%3C%2Fscript%3E%0A&uid=GNlUBmxXuhYLAcQt0AszBWkr3nB2) (Will Require A Valid API Key)

You Need To Replace The String Attached To "apiKey" with your api key.

**A Few Things To Keep In Mind**

Our Global Policies Still Apply To Projects Deployed With Our API. View Them At: https://www.orionide.cf/policy/

If Any Of Our Policies Are Broken By Projects Launched With With Your API Key The Account Associated With That API Key Will Be Terminated!
