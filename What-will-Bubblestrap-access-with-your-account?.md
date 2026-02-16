What does Bubblestrap do with my account?
Account access is **TURNED OFF** by default, but if you turn it on, here is exactly what’s happening behind the scenes (and why):

1. It only shows your profile

**API:** ```https://users.roblox.com/v1/users/authenticated```
- Bubblestrap only looks at your Username and Avatar.

2. It keeps your settings working

**API:** ```https://clientsettings.roblox.com/v2/user-channel```
- It checks if you are using the Standard or Beta version of Roblox.
Why? Roblox updates differently for everyone.

3. It updates your Discord RPC

**API:** ```https://games.roblox.com/v1/games?universeIds=[ids]```
- It looks at the name of the game you just joined.

Why? This lets your Discord profile show your friends exactly what you’re playing like "Playing: Blox Fruits" instead of just "Roblox."

The No-Go Zone
- Bubblestrap cannot and will never access:

- See or spend your Robux.

- See your password., etc.

NOTE: If we ever need to add more features, we’ll let you know in our Discord first. Your privacy comes first!