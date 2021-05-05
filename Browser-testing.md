# Google Chrome desktop
This is also the browser and environment I use for developing websites and web applications.

Everything works as expected, all my html elements work as expected, my css looks like I had intended it to look and my JavaScript works as intended and is not showing any errors. Also when turning off cookies I don't get any errors, whilst some of the functionality and mostly the integrity of the polls gets lost when disabling cookies (everyone can vote infinitely). Also making users create accounts would not solve this problem since you need cookies for things like sessions to work. Disabling JavaScript will remove the ability for a user to subscribe to a Poll. This is because subscribing to a poll so that you can receive notifications doesn't work without client-side JavaScript. 

# Firefox desktop

Everything works as expected, all my html elements work as expected, my css looks like I had intended it to look and my JavaScript almost works as intended. There was an issue with posting a subscription from the client to a route. It kept giving me errors and after looking into it I found out that I forgot to end the request on the server which then gives a response to the client to let the client know the request has ended. This was a weird one since I thought the fetch api would work the same way on both browsers. Maybe chrome has some sort of fallback which causes it to end requests automatically without giving an error. I might consider using Firefox in the future as my main development browser since it isn't as forgiving as Chrome is. 

# Chrome mobile

Everything works as expected, my html elements work. I tested this on different days and the first day I tested push notifications on my android phone I didn't receive notifications, but since I couldn't find anything online about push notifications not working on my phone I thought something was wrong with my code. The second day I tested push notifications I suddenly got 3 notifications of closed polls on my phone. This means that or something is wrong with my code, or nothing is wrong with my code and I was unlucky, or my website just decides daily if it works or not...

# Safari mobile

Ios devices do not support PushManager yet, so push notifications don't work in this browser (yet). This also means that because I have a fallback for when my JavaScript does not find PushManager in the window object that it will also not show the subscribe button. Everything else works as expected since most of my code is server side which relies on the node version the server is using. 