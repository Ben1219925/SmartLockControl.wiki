Packages need to be manually included in AWS Lambda to be used below is an example using the requests package
1. Install Requests Locally
```Sh
mkdir my_lambda_function
cd my_lambda_function
pip install requests -t .
```
2. Add Your Lambda Function Code: Create a file named lambda_function.py in the same directory with your function code.
3. Zip the Contents: Zip all the contents of the my_lambda_function directory.
```Sh
zip -r9 ../my_lambda_function.zip .
cd ..
```
Upload the Zip File:

* Go to the AWS Lambda Console.
* Select your function.
* Under the "Code" section, choose "Upload from" and select "Zip file."
* Upload the my_lambda_function.zip file.
