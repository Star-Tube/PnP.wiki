# Making a recruiter bot

Why a recruiter? It is generally seen in the PnW scripting community as a good first project so it seems like it would be a good project to show done with this package.

To start we need to import the package and set the key

```py
import PnP

PnP.key(input("Please input api key: "))
```

Next, we need to gather information about the message and requirements for the recruiter

```py
min_cities = input("Please input minimum city count: ")
message = input("Please input message: /n")
subject = input("Please input subject: ")
requirements = f"alliance_id:0, min_cities: {min_cities}"
```

Then, we need to create a Nations() object and use Nations.update_short() to get a list of relevant nations:
```py
nations = PnP.Nations()

nations.update_short(static=False, requirements=requirements)
```
Lastly, we just use send_message() to send out the all the messages at once:
```py
PnP.send_message(nations, message, subject)
```

What it looks like all put together:
```py
import PnP

# Set Key
PnP.key(input("Please input api key: "))

# Gather Requirements and Message information
min_cities = input("Please input minimum city count: ")
message = input("Please input message: \n")
subject = input("Please input subject: ")
requirements = f"alliance_id:0, min_cities: {min_cities}"

# Define a Nations() object to hold all our nations' data
nations = PnP.Nations()

# Use Nations.update_short() with static set to False to gather all valid nations to send the recruitment message to
nations.update_short(static=False, requirements=requirements)

# Use send_message() to finally send all the messages. It will iterate over the messages and send them all very quickly
PnP.send_message(nations, message, subject)
```