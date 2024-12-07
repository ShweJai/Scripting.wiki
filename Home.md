
Scripting Task


Task Description:

Create a shell script to print the HTTP error code of guvi.in & print, the success/failure message based on the error code response
Given a file, replace all occurrence of the word "give" with "learning" from 5th line till the end in only those lines that contain the word "welcome"


#!/bin/bash

# Check HTTP response code for guvi.in
response_code=$(curl -s -o /dev/null -w "%{http_code}" http://guvi.in)

# Print the response code and success/failure message
echo "HTTP Response Code: $response_code"
if [[ $response_code -ge 200 && $response_code -lt 300 ]]; then
  echo "Success: The website is accessible."
elif [[ $response_code -ge 400 && $response_code -lt 500 ]]; then
  echo "Failure: Client-side error occurred. Check the URL or request."
elif [[ $response_code -ge 500 ]]; then
  echo "Failure: Server-side error occurred. Try again later."
else
  echo "Unknown response. Please verify the URL."
fi

2. Replace Word in File (Conditionally from 5th Line)
#!/bin/bash

# Input file name (modify this to the actual file path)
input_file="input.txt"

# Process the file from the 5th line onwards
# Replace "give" with "learning" only in lines containing "welcome"
sed -i '5,${
  /welcome/ {
    s/\bgive\b/learning/g
  }
}' "$input_file"

echo "Replacement completed in $input_file."
