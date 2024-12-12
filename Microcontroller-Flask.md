For the Amazon Lambda to talk with the micro-controller the flask library is used to create a web server for communications

Example script

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/api/alexa', methods=['POST'])
def alexa_webhook():
    data = request.json
    if data['directive']['header']['name'] == 'UnlockIntent':
        unlock_door()
        response = build_response("Unlocking the door.")
    elif data['directive']['header']['name'] == 'LockIntent':
        lock_door()
        response = build_response("Locking the door.")
    else:
        response = build_response("Unknown command.")
    return jsonify(response)

def unlock_door():
    # Code to unlock the door
    print("Door unlocked")

def lock_door():
    # Code to lock the door
    print("Door locked")

def build_response(output):
    return {
        'version': '1.0',
        'response': {
            'outputSpeech': {
                'type': 'PlainText',
                'text': output
            },
            'shouldEndSession': True
        }
    }

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```