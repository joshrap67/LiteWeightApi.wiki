Cloud Run's purpose is to actually run the API. Unfortunately there are cold starts since I have the minimum instance set to 0. If I wanted to eliminate cold starts I could change this to at least 1 but then would of course get charged for it always running.

Not much is really needed to set it up other than following the instructions in the readme and setting the environment variables.