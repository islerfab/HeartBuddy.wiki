Markup language explanation: [Link](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

# TODO
## Startup page (done by caregivers)
* Add emergency phone numbers
* Advanced:
 * Set thresholds manually -> send it to arduino to adjust settings

### Technically
* How to have an activity that only opens when there's no emergency number registered OR on reset
* How to store the numbers -> key/value store of application itself OR SQLite

## Emergency logic (background task)
* Send text message incl. location & recent heart data

### Technically
* Best practice for having a background service running all the time (even if app is not active)?
* Text message for now = pop-up "I would have sent a message now"

## Dashboard
* Main activity
* Charts for heart rate / emergency history
* ...