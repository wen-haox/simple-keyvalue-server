# AGENTS.md

## Cursor Cloud specific instructions

This is a pure Python TCP key-value server with no external dependencies (uses only the standard library). Python 3.10+ is required (3.12.3 is available in the environment).

### Running the server

```bash
python3 http_server.py <port>
```

The server blocks forever handling one client connection at a time. It does NOT print any startup banner—verify it's running by checking the port (e.g., `netstat -tlnp | grep <port>`).

### Running tests

```bash
python3 test_client.py <port>
```

The server must already be running on the same port. Each `test_client.py` invocation opens and closes multiple TCP connections, so there is no persistent state between test runs (though the server retains its in-memory state across connections).

### Lint / type-check

No linter or type checker is configured in the repository. You may run `python3 -m py_compile http_server.py` and `python3 -m py_compile test_client.py` to verify syntax.

### Key caveats

- The server handles **one client at a time** (single-threaded, blocking accept loop). A second concurrent client will queue until the first disconnects.
- `netcat` (`nc`) is not installed in the Cloud VM. Use a Python socket script or `test_client.py` for testing.
- The server has no graceful shutdown mechanism other than Ctrl+C / SIGINT.
- All data is in-memory and lost when the server restarts.
