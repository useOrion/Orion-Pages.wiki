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

You Need To Replace The String Attached To "apiKey" with your api key.

**A Few Things To Keep In Mind**

Our Global Policies Still Apply To Projects Deployed With Our API. View Them At: https://www.orionide.cf/policy/

If Any Of Our Policies Are Broken By Projects Launched With With Your API Key The Account Associated With That API Key Will Be Terminated!
