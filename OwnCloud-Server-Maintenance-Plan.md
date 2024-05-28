# Operational Exercise Plan: Application Uptime

## Objective
Ensure the continuous uptime of OwnCloud on the application server throughout the evaluation period.

## Key Dates
- **Start Date:** Wednesday, 29th May at 8:00 AM
- **End Date:** Thursday, 13th June at 17:00

## Team Responsibilities
1. **Monitoring and Alert System:**
   - Utilize Nagios and Azure uptime monitoring tools for real-time monitoring.
   - Set up alerts to promptly notify in case of any disruptions.
   - Regularly check system logs and dashboard for performance and status.

2. **Backup and Recovery Plan:**
   - Familiarize with the provided recovery script and backup procedures.
   - Test the recovery script to ensure its effectiveness.
   - Conduct regular backups of data and configurations.

3. **Availability Support:**
   - Dali and Andy will be available during normal working hours for server restoration.
   - Coordinate with them promptly if needed.

## Documentation Requirements
- Provide evidence of uptime through monitoring and alert system logs.
- Answer documentation questions regarding uptime strategies, recovery plan implementation, effectiveness of practices, and areas for improvement.

## Special Considerations
- Notify the lecturer beforehand if there are any work commitments or schedule constraints.
- Promptly inform the lecturer in case of unforeseen urgent matters during the assessment period.

## Evaluation Criteria
- Continuous uptime of OwnCloud.
- Effectiveness of monitoring and alert systems.
- Adherence to best practices and documentation requirements.
- Timely communication and collaboration within the team.
- Quality of documentation and justification for actions and decisions.

## Schedule
- **Primary Contact:** Dali will be the primary contact person for the first half of the assessment period.
- **Rotation:** Each team member will take responsibility for the second half of the time.

By adhering to this plan, we aim to ensure the uptime of OwnCloud, effectively utilize monitoring tools, and provide comprehensive documentation to meet the assessment criteria.

## Script to be run in case of web server going down

**The below script is to be run in case of server outage. This will restore the server to the most recent backup and ensure that the webserver is running correctly. NOTE: This script is only to be run when the error has been identified**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/6dc84397-82a3-40a6-b868-6e107c20c05d)
"The script is located in `/usr/local/bin` directory"

