This Project includes 2 Commits/files. One is the CLI Weather App and the other is the Web Version. Details on how to run and Test are provided below.

**CLI Weather App**

Test Your Agent!

In the terminal window, run your completed agent:

$ python weather_agent_cli.py

Try these test cases:

"Seattle" (should work well - major city)
"90210" (tests ZIP code recognition)
"New York City" (tests city name variations)
"National park near Homestead in Florida"
"Largest City in California"
Congratulations! You've built a working AI agent that demonstrates all the key agentic AI patterns! 🎉

Initial commit for interacting with Claude Sonnet 4.5 and getting Weather using 2 API Calls. Points API and Forecast API.

Amazon Bedrock Client: We create a connection to Amazon Bedrock in us-west-2
Model Selection: We specify Claude 4.5 Sonnet as our AI model
Message Format: We structure our prompt in the format Claude expects
Configuration: We set parameters for response length and creativity
Error Handling: We catch and handle any connection issues

execute_curl_command(): Our agent's "hands" - executes HTTP requests
generate_weather_api_calls(): Our agent's "planning brain" - figures out the right API calls
get_forecast_url_from_points_response(): Extracts forecast URL from Points API response
process_weather_response(): Our agent's "analysis brain" - makes sense of complex weather data

Agent now demonstrates the full agentic AI pattern:

1. Planning: AI analyzes the location and plans the API calls
2. Action: Agent executes the planned API calls in sequence
3. Processing: AI analyzes the raw weather data and creates insights
4. Response: Agent presents results to the user

**Run Your Weather Web Application**

Now, in the terminal window, let's run the Streamlit web interface:

$ streamlit run weather_agent_web.py

You should see output like:

You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://192.168.1.100:8501

**Explore the Web Interface**
🎯 Key Features to Try:
Interactive Input: Enter different locations and see real-time processing

Step-by-Step Visualization: Watch each phase of the agentic workflow:

AI Planning Phase
Points API Execution Phase
URL Extraction Phase
Forecast API Execution Phase
AI Analysis Phase
Results Display
Raw Data Inspection: Expand the "View Raw API Response" sections to see the complex JSON data your agent processes

Real-time Status: Monitor the agent's progress in the sidebar

Example Queries: Try the suggested examples (Seattle, 90210, New York)
