Run sshd in the job environment for interactive debugging, reachable as a Tor onion service.

### Usage

* Add the action to your job.
  ```yaml
  - uses: mmilata/runner-ssh-action@v1
  ```
* Start the workflow.
* Wait for the onion address to appear in the workflow log.
* Connect from your workstation using the command from previous step and do the debugging. Tor needs to be installed and running.
  ```sh
  # example
  ssh -o ProxyCommand='nc -x localhost:9050 %h %p' runner@h2x7nbgcb3teqn6cih3smrpp6em7ppt25w3lm3gzyukvgc3lrngy4did.onion
  ```
* Stop the SSH server and let the job continue.
  ```sh
  ~/stop-ssh.sh
  ```

### Inputs

| Name      | Required | Description                                                                                        |
| -         | -        | -                                                                                                  |
| `minutes` | No       | How long to keep sshd running. Defaults to 60.                                                     |
| `ssh-key` | No       | SSH pubkey accepted for login. Defaults to the GitHub keys of the user who trigerred the workflow. |
