# Quick Start: Specific Contribution Tasks

This document lists **specific, actionable tasks** you can start working on right now.

## 🎯 Immediate Action Items

### 1. Remove Deprecated Function (Easy - 30 minutes)

**File**: `fastapi/utils.py`  
**Function**: `generate_operation_id_for_path()` (lines 204-216)

**Task**: This function is deprecated and marked for removal. It's not used internally.

**Steps**:
1. Search for any external usage of this function
2. If none found, remove the function
3. Update any imports if needed
4. Run tests to ensure nothing breaks

**Why**: Clean up deprecated code that's no longer needed.

---

### 2. Improve Type Hints (Easy-Medium - 1-2 hours)

**File**: `fastapi/utils.py`  
**Lines**: Multiple `# type: ignore` comments

**Task**: Review and improve type hints, removing unnecessary `# type: ignore` comments.

**Specific areas**:
- Line 111: `return v1.ModelField(**v1_kwargs)  # type: ignore[no-any-return]`
- Line 124: `return v2.ModelField(**kwargs)  # type: ignore[return-value,arg-type]`
- Lines 175-200: Multiple type ignores in `create_cloned_field()`

**Steps**:
1. Understand what each type ignore is suppressing
2. Try to fix the underlying type issue
3. If fixable, remove the ignore comment
4. If not fixable, add a comment explaining why

**Why**: Better type safety and IDE support.

---

### 3. Clean Up Pydantic v1 TODOs (Medium - 2-4 hours)

**Files**: Multiple test files  
**Pattern**: `# TODO: remove when deprecating Pydantic v1`

**Task**: After Pydantic v1 is fully deprecated, remove all Pydantic v1 test code.

**Example files**:
- `tests/test_tutorial/test_body/test_tutorial001.py` - Multiple TODOs
- `tests/test_tutorial/test_query_params/test_tutorial005.py` - TODO at line 30
- Many more in `tests/test_tutorial/` directory

**Steps**:
1. Wait for official deprecation announcement
2. Remove Pydantic v1 test cases
3. Clean up conditional code
4. Update test utilities

**Why**: Simplify test suite and reduce maintenance.

---

### 4. Add Missing Documentation Examples (Easy - 1 hour each)

**Area**: Documentation examples

**Tasks**:
- Add more examples to `fastapi/exceptions.py` docstrings
- Add examples to `fastapi/security/` modules
- Create more "how-to" guides in `docs/en/docs/how-to/`

**Example**: Add example to `HTTPException` class showing more use cases:
```python
# Current: Has basic example
# Could add: Examples for different status codes, headers, etc.
```

**Why**: Better developer experience and easier onboarding.

---

### 5. Improve Error Messages (Medium - 2-3 hours)

**File**: `fastapi/exceptions.py`  
**Class**: `ValidationException`

**Task**: Enhance error messages to be more helpful and actionable.

**Current**: Basic error formatting  
**Improvement**: Add suggestions, context, links to docs

**Example**:
```python
# Current error message might be:
# "1 validation error: {'loc': ['body', 'name'], 'msg': 'field required'}"

# Could be improved to:
# "1 validation error in request body:
#   Field 'name' is required at body.name
#   Hint: Make sure to include 'name' in your request body
#   See: https://fastapi.tiangolo.com/tutorial/body/"
```

**Why**: Better debugging experience for users.

---

### 6. Add Request ID Middleware (Medium-Hard - 4-6 hours)

**New Feature**: Request ID tracking middleware

**Task**: Create a middleware that:
- Generates unique request IDs
- Adds them to response headers
- Includes them in logs
- Makes debugging easier

**File**: Create `fastapi/middleware/request_id.py`

**Why**: Very useful for production debugging and request tracing.

---

### 7. Enhance Logger Configuration (Easy-Medium - 2 hours)

**File**: `fastapi/logger.py`  
**Current**: Very basic logger setup

**Task**: Enhance logger with:
- Better formatting
- Structured logging support
- Context variables (request ID, etc.)
- Configurable log levels

**Why**: Better observability in production.

---

### 8. Add Rate Limiting Middleware (Medium-Hard - 4-8 hours)

**New Feature**: Built-in rate limiting

**Task**: Create rate limiting middleware with:
- Token bucket or sliding window algorithm
- Per-route or per-user limits
- Configurable storage backends
- Clear error responses

**File**: Create `fastapi/middleware/ratelimit.py`

**Why**: Common need, currently requires external libraries.

---

### 9. Improve OpenAPI Schema Generation (Medium - 3-4 hours)

**File**: `fastapi/openapi/utils.py`

**Tasks**:
- Add more schema examples
- Improve schema descriptions
- Better handling of complex types
- Performance optimizations

**Why**: Better API documentation and client generation.

---

### 10. Add More Security Headers Middleware (Medium - 2-3 hours)

**File**: `fastapi/middleware/`  
**New**: Security headers middleware

**Task**: Create middleware that adds security headers:
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
- etc.

**Why**: Security best practices, currently manual.

---

## 📋 Testing Your Changes

Before submitting any PR:

1. **Run tests**:
   ```bash
   pytest tests/
   ```

2. **Check coverage**:
   ```bash
   bash scripts/test-cov-html.sh
   ```

3. **Check formatting**:
   ```bash
   ruff check .
   ruff format .
   ```

4. **Run type checking** (if available):
   ```bash
   mypy fastapi/
   ```

---

## 🎓 Learning Resources

Before contributing:

1. **Read the code**: Understand how FastAPI works internally
2. **Study existing PRs**: See how others contribute
3. **Join discussions**: GitHub Discussions for ideas
4. **Start small**: Fix a typo, improve a docstring first

---

## 💡 Pro Tips

1. **One change per PR**: Keep PRs focused and reviewable
2. **Add tests**: Always add tests for new features
3. **Update docs**: Document your changes
4. **Follow style**: Match existing code style
5. **Be patient**: Code review takes time

---

## 🚀 Ready to Start?

Pick one task from above and:

1. ✅ Create a branch: `git checkout -b your-task-name`
2. ✅ Make your changes
3. ✅ Run tests
4. ✅ Commit: `git commit -m "feat: your change description"`
5. ✅ Push: `git push origin your-task-name`
6. ✅ Create PR on GitHub

Good luck! 🎉
