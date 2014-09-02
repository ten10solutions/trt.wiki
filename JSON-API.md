Results can be uploaded to **trt** via a JSON HTTP API.

For example:

    curl -H "Content-Type: application/json" --data @batch.json http://localhost:9000/api/batches

`batch.json`:

    {
      "name": "Example batch",
      "url": "http://www.example.com/",
      "executionTime": 1409669831796,
      "duration": 2234,
      "executions": [
        {
          "test": {
            "name": "First test",
            "group": "Test suite"
          },
          "passed": true,
          "summary": "Passed, no errors",
          "log": "Log line 1\nlog line 2\nlog line 3",
          "executionTime": 1409669831796,
          "duration": 1234
        },
        {
          "test": {
            "name": "Second test",
            "group": "Test suite"
          },
          "passed": false,
          "summary": "Failed, some problem happened",
          "log": "Log line 1\nlog line 2\nlog line 3",
          "executionTime": 1409669831796,
          "duration": 1000
        }
    
      ]
    
    }