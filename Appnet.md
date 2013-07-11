## What is Appnet
Head to an [Urbini readme] (https://github.com/urbien/urbini/blob/master/README.md) for the Appnet rationale.

## Appnet intro
There are several ways for apps to communicate today. There is IFTTT, and Zapier, and there is mashups. How is Urbini different?

1. Urbini is open. Anyone can write an Urbini adapter to any existing Web API. Check out those we wrote already (link coming up). Once an Urbini JS adapter to app's WebAPI is created, any app (with the permission from the user) can access other app's data in a uniform way [as Backbonejs models]. 

2. Urbini is not limited to point-to-point app communications of IFTTT. Urbien is not [pipes, like Zapier] (https://zapier.com/developer/), it is a graph. Why does it matter? Because now you can write an app that draws data from many other apps as if it was one database. Wait, no ifs, it is one database, on user's machine.

3. Urbini is client-centric. Unlike IFTTT and Zapier, and like most mashups, inter-app communications in Urbini happen on the client. Unlike mashups, which require writing a glue code, Urbini unifies all communications around a local, client-side database. 

4. Appnet automation. The coolest thing about data-centric vs api-centric comms is that now automation becomes possible. Urbini takes advantage of that by providing generic UI (backbone views with client-side templates) for types of data, by allowing to create triggers and other types of inter-app scripts, by providing unified sync service, by supporting push notifications, etc. 

5. Appnet dev. Generic Urbien Views and templates can be cloned and customized. In fact the whole app can be forked Github-style. Look at the Edit App menu for 'fork me', and the right-side menu (in top navbar on any resource view) for cloning templates and views.

6. Urbini is open source. But you already know that, silly.