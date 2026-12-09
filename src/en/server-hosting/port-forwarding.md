# Port Forwarding

```admonish warning
Obligatory warning: If you manage to mess up your router configuration, you may give attackers access to your network. We are not responsible if you press the wrong buttons on your router interface.
```

```admonish info
If you already know how to port forward: SS14 uses ports `1212/tcp` **and** `1212/udp` by default.
```

If you are hosting from a consumer/residential connection, you probably need to **port forward** to make your game server accessible from the outside world. If this is your first time doing something like this, this guide will try to help you.

Exactly how to do this depends on your network's router and internet service provider (ISP). We cannot hope to account for all possible details and problems you may run into. Depending on your ISP/router it may even be impossible to port forward directly from your home connection, and you may be forced to contact your ISP or use a VPN service instead.

Note that **none of this is unique to Space Station 14**. "Port Forward" is a standard term you can plop into Google. There's been decades of people doing this for other games, like Minecraft. If you do not manage to get it working with this guide alone, may want to put some combination of your ISP name + "Port forward" into Google.

```admonish info title="Important Notes for basically everything here"
Yes, this guide may grossly oversimplify some networking concepts.

You can use [this site](https://www.whatismyip.com/) to retrieve your public IP address if you don't have it already.

If have an IPV6 address (looks kinda like this ``fd11:5ee:bad:c0de::ab3:3d03``) make sure to include square brackets (``[fd11:5ee:bad:c0de::ab3:3d03]``) when in the direct connect menu.

Some routers do not support/do not have [NAT Hairpinning](https://en.wikipedia.org/wiki/Network_address_translation#NAT_hairpinning) supported/enabled. This will mean that in some cases you may be **unable to connect** using your public IP on your own network.

To test your connection, we suggest either: 
- Getting a friend to try to attempt to join the server.
- Try port forwarding test sites like [this one](https://www.yougetsignal.com/tools/open-ports/). Note these sites can only test the TCP port, sites claiming to support checking UDP are gonna be unreliable.
- Getting into a mobile hotspot/connecting to a public VPN on another device.
```

## VPN services

If you are using some form of VPN, probably all the info in this guide is irrelevant as the VPN necessarily changes the network of your computer.

You can try to see if port forwarding is supported by your VPN service, in which case it will probably be pretty reliable and easy to do.

Using a VPN service may also be the only option you have if your ISP otherwise makes port forwarding impossible. More information [here](#vpn-networks-zerotiertailscalehamachi)

## UPnP Port Forwarding

The first thing to try is to enable UPnP port forwarding in the server configuration. The game server will try to automatically port forward by contacting your router. This may not work on all routers, and on some other routers you may first need to enable UPnP in the settings. Though if it does work, this is by far the easiest method.

*See also: [Config File Reference](../general-development/tips/config-file-reference.md)*

Open `server_config.toml` in a text editor. You should be able to find a section that looks like this:

```toml
# Automatic port forwarding!
# Disabled by default because you may not want to do this.
# upnp = true
```

Remove the leading `#` in front of `upnp` like so:

```toml
# Automatic port forwarding!
# Disabled by default because you may not want to do this.
upnp = true
```

Save the file and try to restart your server. If all goes well, you should see a message like this in the server console:

```
[INFO] net.upnp: Peer 0.0.0.0: Successfully UPnP port forwarded 1312/udp and 1312/tcp
```

If it failed, you will instead see an warning like this:

```
[WARN] net.upnp: Peer 0.0.0.0: Failed UPnP port forwarding, your server may not be accessible. Check with your router's settings to enable UPnP or port forward manually
```

Getting a success message does not mean it 100% worked, some routers lie (or they don't know they are behind CGNAT, more on that below.)

If it succeeds and your server is accessible from the outside world, great! If it doesn't work, read on.

## Manual Port Forwarding

```admonish info
Disable UPnP from your config if you are going to do manual port forwarding. It may cause issues.
```

```admonish info
It is extremely common for your ISP to install a router for you. Because of this, "check your router's manual" may instead involve "check your ISP's help site or ask their support".

If you do have your own router, there may be somebody in your house that knows how to do this, so ask them.
```

You will have to open your router's settings interface, and port forward from there. **Instructions may vary heavily based on router model.** We'll try to provide a general outline that might work for a lot of routers, but if it's not applicable you will need to check with your router's manual or check with your ISP.

I will be using screenshots from my own router (an Asus RT-AX86U) as a guide. Your router will most likely look far different.

### Step 1: Access your router settings

There are many different ways that your router allows you to access its settings. I will now list a couple possible ones:

* By accessing the router via your web browser
* Using a standalone program (e.g. Apple Airport hardware)
* Opening your account settings on your ISP's website

We will only be covering the first option here.

First you will need to figure out the IP address of your router. This is usually simple enough but depends on your computer operating system.

If you are on **Windows**, open **Command Prompt** and run `ipconfig`. It will list the network interfaces of your PC, which look something like this:

```
Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . :
   IPv4 Address. . . . . . . . . . . : 192.168.50.3
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.50.1
```

As your PC may very likely have multiple network interfaces, you will need to find the one that's connected to your router. That means it usually has an IP address listed that looks something like this: `192.168.xxx.xxx` or `10.xxx.xxx.xx`.

In this case, there are two important IP addresses: `IPv4 Address` is the address of your computer on your local network (**you will need this later**), and `Default Gateway` is the address of your router.

Grab the address of your router (the gateway address) and copy-paste it into your browser's address bar:

![router-address-bar.png](../assets/images/router-address-bar.png)

In the best case scenario, you now have some sort of login screen open:

![router-login.png](../assets/images/router-login.png)

If you don't know the login credentials, some things you may want to try:

1. Checking the router unit to see if there's a sticker or something
2. Checking any documentation from your ISP
3. Trying your wifi password
4. Asking your family
5. Trying common combinations like "admin" "admin"

### Step 2: Port forward

Assuming you managed to open your router's settings and log in, you now need to port forward.

Try to find anything that sounds like "port forward" in your router settings. This is far too specific between routers to even begin trying to guide you.

When you do find it, you'll want to look for some form of "add" button to add another port mapping. Exact menus vary, but the information you will probably need to enter is:

* Protocol: both UDP and TCP. (If you can only do one at a time, add two separate mappings insetead)
* External Port: 1212
* Internal Address: your computer's local network address from step 1

![router-forward-add.png](../assets/images/router-forward-add.png)

Save the settings or something.

If this failed too, we have one last check.

## Check your computers firewall
If you are certain you did not mess up the above (or you are using your regular rented linux server), our last hope is to check for if your computer has it's own firewall active and blocking the connection.

If you are on MacOS or Linux you will have to do your own research. Especially on linux as there are many firewall programs.

I will cover Windows here

1. Search for "Windows firewall" and open it
2. At the top, click on "Action" --> "New rule"
3. Change the option to "Port"
3. Type "1212" as the port and make it a tcp rule (or whatever you set your port to if you changed it)
4. Ensure "Allow the connection" is selected and that the rule applies everywhere (domain, private, public)
5. Name it anything and do the steps again for udp instead.

If you did this step correctly, then maybe it works! If it still doesn't work, uhhhh...

## ISP Fuckery

If you did the above steps correctly and your server **still** isn't globally accessible, your ISP may be getting in the way.

The most common reason for this is that your ISP uses Carrier-grade NAT ("CGNAT") which makes port forwarding impossible. Another possible reason we've heard about is that certain network ports or protocols are automatically blocked by them. 

You maybe can try changing your server port to ``25565`` which is what minecraft uses and may look less sus to your ISP if they are blocking certain ports.

You are probably best off contacting your ISP’s support or checking their site or networking forums in your country to see what you can figure out. Some ISPs may allow exemptions to CGNAT, others may do it but will charge you for it, and so on.

### So what now?

If you were reading to host a **public server** (public on the hub for random players to join) we suggest you purchase hosting, these alternatives are only suitable for people interested in **hosting for friends**.

```admonish info
We do not endorse or maintain any of these programs.

If you encounter any issues with any of them please contact the developers of the program instead of us.

These are just suggestions by us that we have seen work.
```

We can't really do much anymore to help other than give suggestions. We made some below that we heard have worked.

Essentially from this point on, you will need external help to make your server reachable if you can't get your ISP to help.

## Tunneling services (Like playit.gg, localtonet)

```admonish warning
Do note tunneling services will cause everyone's IP to appear as coming from the same location which will make IP bans impossible. If `console.loginlocal` is enabled (which it is by default) it will result in **everyone** gaining admin access.

The servers IP address might change unexpectedly depending on the service, which means your favorite server entry may stop working after a while.
```

```admonish danger "Playit.gg is not guaranteed to be free anymore. And localtonet kinda sucks."
As of 2026-05-26 I discovered that playit is restricting the use of tcp + udp for their tunnels for free users.

I was instead gonna document localtonet, but they have a 1GB monthly data limit. Which with my napkin math will get quickly spent (Like about 1 hour worth of time with 10 players. Or like 5 hours with 2 players... per month.) so I decided not to because this is probably not gonna be enough for a lot of players to find enjoyable.

I will be keeping the tutorial here just in case, but do note this method will probably no longer work (for free) unless you are willing to pay... and if you are willing to pay honestly just rent out a linux server and host the server there instead by that point.
```

Tunneling services tunnel player connections through their unrestricted network and back to your computer. It is essentially a "reverse VPN".

If all you want is a simple server to play around with friends. This is by far the easiest option. It also hides your public IP.

This guide will cover playit.gg here. Instructions should be similar for other programs. Make sure the tunneling program you choose supports both TCP and UDP traffic!

1. [Download and signup](https://playit.gg/) for playit.gg (Guest account won't work) and setup the program with their instructions.
2. When asked for a tunnel type, switch it to "TCP+UDP"
3. When asked for a "Local port" type your server's port, in most cases ``1212``. Then "Add tunnel"
4. Once the tunnel initializes, you should have a domain and IP. This is what you share with your friends, start your server if you have not already. They should be able to connect with either the domain or the IP they give you. The domain will also be in the console of the playit.gg app for quick copying.

Every time you need to host a server, make sure to start the relevant tunneling app first.

## VPN networks (Zerotier/Tailscale/Hamachi)

```admonish warning
Be careful with who you allow access using these programs. When multiple computers are on the same internal network, they can communicate directly with each other. This means that any device connected could, in theory, access shared files, printers, or even attempt unauthorized actions if not properly secured. Ensure you trust the people that get access and turn it off when not using it.
```

VPN software is able to create a local private network. It is essentially like you have a virtual LAN party of computers connected to each other.

All these programs will require all your friends to download the VPN software of choice, somehow join a network with each other (search for instructions), and then joining using the local IP address created by the program of the computer running the SS14 server.
