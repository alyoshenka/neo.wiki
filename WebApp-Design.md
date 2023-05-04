
Original WebApp Design:

![image](https://user-images.githubusercontent.com/38815390/236101151-d785f82c-f78f-439b-be06-5dbdd18dafa7.png)

This is just about exactly what it looks like now:

![image](https://user-images.githubusercontent.com/38815390/236101597-6d75066a-3cdf-4077-894e-e89df9eff85b.png)

# Visual Design

In terms of overall design, so long as all the [Needs](https://github.com/alyoshenka/neo/wiki/WebApp-Design#need-to-haves) and most of the [Really Wants](https://github.com/alyoshenka/neo/wiki/WebApp-Design#really-want-to-haves) are there, and it looks decent, the design can be anything.

## Need-to-Have's:
- Log In/Out: 
    - Authentication is not so much of an issue as being able to track what use is performing what operations (for metrics). Ideally it would be nice to have "guest" functionality so that anyone could mess around with it without making an account. Maybe guests could only interact with the webpage and not be able to do anything that publishes to AWS?
- Operation Selection
    - Need to be able to view the capabilities of the app as well as utilize them. Right now this is implemented with simple buttons and text fields, but ideally it would look a littler bit nicer. Todo: explain more what I mean and come up with a direction to improve (see Update Neopolitan problem)

## Really-Want-to-Have's:
- Connection Status
    - It's nice to see whether the application is actually connected to AWS. Might be a good idea to include a tooltip or something to show what that green dot means
- Connected Devices
    - It's cool to see that there are devices on the other end actually listening to what's going on (in addition to being a useful tool for debugging
- Some form of error display
    - Right now, this is the "MQTT Log", which is useful for debugging purposes but doesn't look very nice. Ideally, instead of these text logs there would just be some sort of error message when things don't work (MUI has some nice ones)

## Nice-to-Have's:
- About Page
    - Explain why this project was created, what purpose it serves, and some "fun" architectural challenges that were encountered
- Board Display
    - Really would like this, but not MVP. It would be neat to implement the Python code for `neopolitan` within JavaScript somehow so that users could see an instantaneous representation of their operations. This extends to some visual for all operations as well (ex a "turn on lights" operation would have a gif of a lightbulb turning on), but that increases complexity dramatically. 


# App Functionality
What does it need to do, in the end? See [project proposal](https://github.com/alyoshenka/neo/wiki/New-Teammate-Onboarding#alexis-component).

# Where Does That Leave Us?
Victor todo/direction

## The Update Operation Issue
todo


