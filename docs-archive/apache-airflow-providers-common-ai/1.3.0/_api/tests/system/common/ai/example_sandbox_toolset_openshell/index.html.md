# tests.system.common.ai.example_sandbox_toolset_openshell

End-to-end system test for SandboxToolset with NVIDIA OpenShell.

## Attributes

## Functions

## Module Contents

### tests.system.common.ai.example_sandbox_toolset_openshell.ENV_ID

### tests.system.common.ai.example_sandbox_toolset_openshell.DAG_ID

### tests.system.common.ai.example_sandbox_toolset_openshell.MARKER *= 'boundary-ok'*

### tests.system.common.ai.example_sandbox_toolset_openshell.STATE_PATH *= '/tmp/airflow_sandbox_e2e'*

### tests.system.common.ai.example_sandbox_toolset_openshell.COUNT_SLEEPERS *= 'n=0; for f in /proc/[0-9]\*/cmdline; do [ "$(tr \\'\\\\0\\' \\' \\' < "$f" 2>/dev/null)" = \\'sleep 300...*

### tests.system.common.ai.example_sandbox_toolset_openshell.CONNECT *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""python3 -c "import socket
try:
    socket.create_connection(('1.1.1.1', 443), 5)
    print('egress=open')
except OSError as e:
    print('egress=denied', e.errno)""""
```

</details>

### tests.system.common.ai.example_sandbox_toolset_openshell.example_sandbox_toolset_openshell()

### tests.system.common.ai.example_sandbox_toolset_openshell.dag *= None*

### tests.system.common.ai.example_sandbox_toolset_openshell.test_run
