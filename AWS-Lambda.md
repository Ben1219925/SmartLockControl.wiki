This Project uses Amazon Alexa to communicate with the microcontroller below are the steps to establish this communication
1. Create a Lambda Function:
* Go to the [AWS Lambda Console](https://console.aws.amazon.com/lambda/)
* Click "Create function"
* Choose "Author from scratch"
* Name your function
* Choose a runtime
* Click "Create function"
2. Write the lambda code

The example code below is the code used for this program to connect to the micro-controller and return proper responses

```python
import json
import requests

def lambda_handler(event, context):
    if 'request' in event:
        request_type = event['request']['type']
        if request_type == "IntentRequest":
            intent_name = event['request']['intent']['name']

            if intent_name == 'UnlockIntent':
                return send_request_to_flask('UnlockIntent')
            elif intent_name == 'LockIntent':
                return send_request_to_flask('LockIntent')
            else:
                return build_alexa_response("Unknown command.")
        elif request_type == "SessionEndedRequest":
            return build_alexa_response("Goodbye!")
        else:
            print("No valid request type found.")
            return build_alexa_response("I'm not sure how to handle that request.")
    elif 'directive' in event:
        directive_name = event['directive']['header']['name']
        print(f"Directive name: {directive_name}")

        if directive_name == 'UnlockIntent':
            return send_request_to_flask('UnlockIntent')
        elif directive_name == 'LockIntent':
            return send_request_to_flask('LockIntent')
        else:
            return build_alexa_response("Unknown command.")
    else:
        print("No valid request found.")
        return build_alexa_response("No valid request found.")

def send_request_to_flask(intent):
    try:
        flask_url = 'http://136.60.155.111:5000/api/alexa'  # Use your laptop's IP address
        payload = {
            'directive': {
                'header': {
                    'name': intent
                }
            }
        }
        response = requests.post(flask_url, json=payload, timeout=10)
        response.raise_for_status()
        data = response.json()
        print(f"Response from Flask server: {data}")
        return build_alexa_response(data.get('response', {}).get('outputSpeech', {}).get('text', 'No message received'))
    except requests.RequestException as e:
        print(f"Error communicating with Flask server: {e}")
        return build_alexa_response("Failed to communicate with Flask server.")

def build_alexa_response(output):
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
```
3. Deploy the function
* Click "Deploy" to save and deploy the function