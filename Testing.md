# Testing

## Running Tests

### From a PowerShell terminal

```powershell
# Run all tests
.\.venv\Scripts\pytest.exe tests/ -v

# Run specific test files
.\.venv\Scripts\pytest.exe tests/services/test_s3_service.py -v
.\.venv\Scripts\pytest.exe tests/services/test_search_service.py -v
.\.venv\Scripts\pytest.exe tests/services/test_document_service.py -v
.\.venv\Scripts\pytest.exe tests/routes/test_search_routes.py -v
```

### From Claude Code / automated tools (bash shell on Windows)

Direct `.exe` paths fail from a bash shell with DLL errors (exit code 3228369023). Use `conda run --prefix` instead, redirecting output to a file:

```bash
powershell.exe -NoProfile -Command "conda run --prefix '.venv' pytest tests/ -v 2>&1 | Out-File -FilePath 'test_results.txt' -Encoding utf8"
# Then read test_results.txt for results
```

See `docs/running-tests.md` for a full DO / DON'T reference.

## Test Structure

```
tests/
├── conftest.py                    # Shared fixtures (FastAPI test app, TestClient)
├── services/
│   ├── test_s3_service.py         # S3 service tests (fake async client)
│   ├── test_search_service.py          # Search service tests (fake Lambda client)
│   ├── test_search_setup_service.py    # Search setup service tests (stub pattern)
│   ├── test_document_service.py        # Document service tests
│   └── test_hello_world.py             # Basic sanity test
└── routes/
    ├── test_s3.py                 # S3 route tests
    ├── test_s3_routes.py          # Additional S3 route tests
    ├── test_document.py           # Document route tests
    ├── test_document_routes.py    # Additional document route tests
    └── test_search_routes.py      # Search route tests
```

## Service Tests (Fake Client Pattern)

Services in this project are thin wrappers around external APIs (AWS, HTTP, etc). For fast and reliable unit tests, the approach is to **fake the dependency** rather than calling the real service.

### Example: S3 Service

`S3Service` creates its own `aioboto3` client internally. In tests, the private `_client()` factory is replaced with a fake async context manager that records calls and returns controlled responses.

```python
import asyncio
from app.services.config import S3Config
from app.services.s3_service import S3Service


class FakeS3Client:
    def __init__(self):
        self.calls = []
        self.get_object_response = {"Body": None}

    async def __aenter__(self):
        return self

    async def __aexit__(self, exc_type, exc, tb):
        return False

    async def get_object(self, **kwargs):
        self.calls.append(("get_object", kwargs))
        return self.get_object_response


fake = FakeS3Client()
service = S3Service(S3Config(bucket_name="unit-test-bucket"))
service._client = lambda: fake  # replace aioboto3 client factory

data = asyncio.run(service.get_file_content(key="docs/a.md"))
assert data == b""
assert fake.calls[-1][0] == "get_object"
```

Full reference: `tests/services/test_s3_service.py`

### Search Service

The search service tests use a **FakeLambdaClient** that mimics `boto3.client("lambda")` with configurable `invoke()` responses. The fake returns JSON payloads matching the Lambda function's response format.

Full reference: `tests/services/test_search_service.py`

## Route Tests (Stub Service Pattern)

Route tests create a **stub service class** with configurable responses and override the FastAPI dependency:

1. Create a stub service with the method you want to test, returning a controlled response.
2. Override the dependency: `fastapi_app.dependency_overrides[get_<domain>_service] = lambda: stub`
3. Make HTTP requests via `TestClient`.
4. Clean up in a `finally` block: `del fastapi_app.dependency_overrides[get_<domain>_service]`

This ensures routes are tested in isolation from external services.

## Test Fixtures (`conftest.py`)

| Fixture | Scope | Description |
|---------|-------|-------------|
| `fastapi_app` | function | Minimal FastAPI app with all routers and error handlers (no lifespan — avoids S3 provisioning during tests) |
| `client` | function | `TestClient` wrapping `fastapi_app` |
| `sample_fixture` | session | Returns `"Hello, World!"` string |

## Writing New Tests

Follow the established patterns:

1. **Service tests**: Create a fake client class, replace `_client()` factory, use `asyncio.run()`.
2. **Route tests**: Create a stub service, override dependency, use `TestClient`, clean up in `finally`.
3. Place service tests in `tests/services/`, route tests in `tests/routes/`.
4. Reference the existing test files and the workflow in `.github/copilot-code-instructions.md` (Step 6).
