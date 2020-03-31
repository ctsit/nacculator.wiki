Welcome to the NACCulator wiki!

Please see the [README.md](https://github.com/ctsit/nacculator/blob/master/README.md) for documentation.

## Visual Studio Code Tips

If you're using VS Code to debug, you can use the following `launch.json` to run NACCulator:
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "redcap2nacc",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}/nacc/redcap2nacc.py",
            "env": {
                "PYTHONPATH": "${workspaceFolder}"
            },
            "args": [
                "-ivp",
                "<data.csv",
                ">data.txt"
            ],
            "console": "integratedTerminal"
        }
    ]
}
```