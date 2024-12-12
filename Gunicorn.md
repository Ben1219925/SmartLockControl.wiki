Always having to run a python script is energy consuming and requires user interaction so the python flask file should only be called manually for testing, for deployment using a tool such as gunicorn is more efficient as it is called when an external request is received without requiring any user interaction on the microcontroller side.

Sure! Here's a comprehensive guide that you can add to your GitHub wiki, outlining all the steps you've taken to set up and run your Flask application with Gunicorn, managed by systemd:

---

## Setting Up a Flask Application with Gunicorn and systemd

This guide covers the steps to set up a Flask application to run with Gunicorn and manage it using systemd for efficient resource management and power conservation.

### Prerequisites

- A Linux server or virtual machine.
- Python and pip installed.
- Flask application ready.

### Step 1: Install Dependencies

1. **Install Flask**:
   ```sh
   pip install flask
   ```

2. **Install Gunicorn**:
   ```sh
   pip install gunicorn
   ```

### Step 2: Prepare Your Flask Application

1. **Create Your Flask Application**: Ensure your Flask app is defined in a file, for example, `temp.py`:
   ```python
   from flask import Flask

   app = Flask(__name__)

   @app.route('/')
   def home():
       return "Hello, World!"

   if __name__ == "__main__":
       app.run()
   ```

### Step 3: Run Gunicorn Manually (Optional)

1. **Test Run Gunicorn**:
   ```sh
   gunicorn -w 4 -b 0.0.0.0:5000 temp:app
   ```

### Step 4: Set Up Gunicorn with systemd

1. **Find Gunicorn Path**:
   ```sh
   which gunicorn
   ```
   - Assume the path is `/home/submarine/.local/bin/gunicorn`.

2. **Create systemd Service File**:
   ```sh
   sudo nano /etc/systemd/system/yourapp.service
   ```

   Add the following configuration, adjusting paths and user names as necessary:
   ```ini
   [Unit]
   Description=Gunicorn instance to serve your Flask app
   After=network.target

   [Service]
   User=submarine
   Group=www-data
   WorkingDirectory=/home/submarine
   ExecStart=/home/submarine/.local/bin/gunicorn -w 4 -b 0.0.0.0:5000 temp:app
   StandardOutput=journal
   StandardError=journal

   [Install]
   WantedBy=multi-user.target
   ```

3. **Reload systemd Daemon**:
   ```sh
   sudo systemctl daemon-reload
   ```

4. **Start and Enable the Service**:
   ```sh
   sudo systemctl start yourapp.service
   sudo systemctl enable yourapp.service
   ```

5. **Check Service Status**:
   ```sh
   sudo systemctl status yourapp.service
   ```

6. **Review Logs (if needed)**:
   ```sh
   journalctl -u yourapp.service
   ```

### Step 5: Verify Flask Server Response

1. **Manual Test**:
   ```sh
   curl -X POST http://localhost:5000/api/alexa -H "Content-Type: application/json" -d '{"directive": {"header": {"name": "UnlockIntent"}}}'
   ```

### Step 6: Troubleshooting

- **Check Gunicorn Logs**:
  - Review logs at the specified locations, such as `/var/log/yourapp/yourapp.err.log` and `/var/log/yourapp/yourapp.out.log`.

- **Ensure Proper Permissions**:
  - Confirm that the user running the Gunicorn process has the necessary permissions to access the application files.

### References

- [Gunicorn Documentation](https://docs.gunicorn.org/en/stable/)
- [systemd Documentation](https://www.freedesktop.org/wiki/Software/systemd/)

---

Feel free to customize this guide further to match your specific setup and environment. If you need any more details or have additional questions, let me know!