# pool-value-monitor
Use computer vision to monitor pool actuators and provide feedback for the automation through home assistant. 

Objective:
Develop an automated system to monitor and control pool actuator positions using visual verification. The system will use an IP camera to capture images of actuator positions before and after activation. These images will be analyzed using Gemini (Google's multimodal AI) to determine the actuator's current position. Based on the analysis, Home Assistant will execute the appropriate action to adjust the actuator. A follow-up image will confirm the change before proceeding to the next automation step.

