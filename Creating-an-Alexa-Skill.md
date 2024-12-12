Great! Now that your AWS Lambda function is set up and working, the next step is to integrate it with Alexa. This involves creating a custom Alexa skill that can trigger your Lambda function. Here’s how you can do it:

### Step-by-Step Guide to Creating an Alexa Skill

1. **Sign In to the Alexa Developer Console**:
   - Go to the [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) and sign in with your Amazon developer account.

2. **Create a New Skill**:
   - Click on "Create Skill".
   - Enter a skill name (e.g., "Smart Door Lock").
   - Choose the "Custom" model and select a language (e.g., English (US)).
   - Click "Create skill".

3. **Choose a Template**:
   - Select the "Start from scratch" template.
   - Click "Choose" to continue.

4. **Set Up the Interaction Model**:
   - In the "Build" tab, go to "Intents" and click "Add".
   - Name your intent (e.g., `UnlockIntent`) and click "Create custom intent".
   - Add sample utterances to your intent, such as:
     ```
     unlock the door
     open the door
     ```

5. **Add Another Intent for Locking**:
   - Similarly, create a `LockIntent` with sample utterances like:
     ```
     lock the door
     close the door
     ```

6. **Configure Endpoint**:
   - Go to the "Endpoint" section in the left-hand menu.
   - Select "AWS Lambda ARN" and enter the ARN of your deployed Lambda function.

7. **Skill Invocation Name**:
   - Go to the "Invocation Name" section in the left-hand menu.
   - Enter the invocation name for your skill (e.g., "smart door lock").

8. **Save and Build**:
   - Save your changes and click "Build Model" to build your interaction model.

### Test Your Skill

1. **Enable Testing**:
   - Go to the "Test" tab and enable testing for your skill.

2. **Test with the Alexa Simulator**:
   - Use the Alexa Simulator to test your skill by typing or speaking phrases like "Alexa, ask smart door lock to unlock the door".

3. **Check Lambda Logs**:
   - Verify that your Lambda function is triggered correctly by checking the CloudWatch logs.

### Example Custom Interaction Model
Here’s what your interaction model might look like for the `UnlockIntent`:
```json
{
    "interactionModel": {
        "languageModel": {
            "invocationName": "smart door lock",
            "intents": [
                {
                    "name": "UnlockIntent",
                    "samples": [
                        "unlock the door",
                        "open the door"
                    ]
                },
                {
                    "name": "LockIntent",
                    "samples": [
                        "lock the door",
                        "close the door"
                    ]
                },
                {
                    "name": "AMAZON.HelpIntent",
                    "samples": [
                        "help"
                    ]
                },
                {
                    "name": "AMAZON.CancelIntent",
                    "samples": [
                        "cancel"
                    ]
                },
                {
                    "name": "AMAZON.StopIntent",
                    "samples": [
                        "stop"
                    ]
                }
            ],
            "types": []
        }
    }
}
```

### Summary
1. **Create Alexa Skill**: Set up a new skill in the Alexa Developer Console.
2. **Define Intents**: Add `UnlockIntent` and `LockIntent` with sample utterances.
3. **Link Lambda Function**: Configure the skill to use your Lambda function as the endpoint.
4. **Test and Validate**: Use the Alexa Simulator and check CloudWatch logs for verification.

This setup should get your Alexa skill up and running, allowing you to control your door lock through voice commands. If you run into any issues or need further assistance, feel free to let me know!