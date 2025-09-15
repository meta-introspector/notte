# Plan for Porting Notte to LLVM using Rust, Lean4, and MiniZinc

Based on my analysis of the current Notte codebase, here's a comprehensive plan for porting the web automation agent framework to a modern technology stack with LLVM compilation, formal verification, and constraint solving capabilities.

## Current Architecture Analysis

The current Notte framework is built as a Python-based system with a modular architecture [1](#0-0) . The core functionality includes web automation agents that interact with websites using Playwright-based browser sessions [2](#0-1) .

The system currently has several key packages:
- **notte-core**: Fundamental operations including AST validation and browser interactions [3](#0-2) 
- **notte-agent**: AI agent logic with LLM integration [4](#0-3) 
- **notte-browser**: Browser session management using Playwright [5](#0-4) 

## Proposed Port Architecture

### 1. **Core Engine Migration (Rust + LLVM)**

**Phase 1: Core Library Replacement**
- Replace the Python core with Rust implementations compiled to LLVM IR
- Port the secure script execution system currently using RestrictedPython [6](#0-5) 
- Migrate the action system and browser observation logic to Rust
- Implement LLVM-based JIT compilation for dynamic script execution

**Benefits:**
- **Performance**: 10-100x speed improvements for core logic
- **Memory Safety**: Rust's ownership system eliminates memory-related bugs
- **Cross-Platform**: LLVM enables easy deployment across architectures
- **Optimization**: LLVM's advanced optimization passes

### 2. **Formal Verification Layer (Lean4)**

**Phase 2: Mathematical Reasoning Integration**
- Implement Lean4 proofs for critical agent behaviors and safety properties
- Formalize web automation constraints and validate agent actions mathematically
- Create verified libraries for common web interaction patterns
- Develop formal specifications for the agent's decision-making processes

**Applications:**
- **Safety Guarantees**: Prove that agents cannot perform destructive actions
- **Correctness**: Verify that automation workflows achieve intended goals
- **Security**: Formally verify the script validation system's security properties

### 3. **Constraint Solving Engine (MiniZinc)**

**Phase 3: Advanced Planning Capabilities**
- Integrate MiniZinc for complex web automation planning problems
- Model web page interactions as constraint satisfaction problems
- Optimize action sequences for efficiency and reliability
- Handle dynamic web content with constraint-based adaptation

**Use Cases:**
- **Path Planning**: Find optimal sequences of actions to complete tasks
- **Resource Optimization**: Minimize LLM API calls while maximizing success rates
- **Conflict Resolution**: Handle competing objectives in automation workflows

## Implementation Roadmap

### Stage 1: Foundation (Months 1-3)
1. **Rust Core Library**
   - Port basic action system and browser interface
   - Implement LLVM compilation pipeline
   - Create FFI bindings for Playwright integration
   - Establish performance benchmarks

2. **Build System Migration**
   - Replace Python packaging with Cargo for Rust components
   - Set up LLVM toolchain integration
   - Configure cross-compilation targets

### Stage 2: Verification Layer (Months 4-6)
1. **Lean4 Integration**
   - Design formal specifications for agent behaviors
   - Implement proof-carrying code for critical functions
   - Create verified web automation primitives
   - Establish theorem proving workflows

2. **Safety Framework**
   - Port and enhance the current script validation system [7](#0-6) 
   - Add formal verification of security properties
   - Implement runtime verification capabilities

### Stage 3: Constraint Integration (Months 7-9)
1. **MiniZinc Engine**
   - Design constraint models for web automation problems
   - Integrate constraint solving into agent decision-making
   - Implement dynamic constraint generation from web page analysis
   - Optimize solver performance for real-time automation

2. **Advanced Planning**
   - Replace current heuristic-based planning with constraint-based optimization
   - Implement adaptive planning for dynamic web environments
   - Add multi-objective optimization for complex workflows

### Stage 4: Integration & Migration (Months 10-12)
1. **Hybrid System**
   - Maintain Python API compatibility during transition
   - Implement gradual migration tools
   - Provide performance comparisons and benchmarks
   - Ensure backward compatibility for existing workflows

2. **Production Deployment**
   - Container-based deployment with LLVM runtime
   - Performance monitoring and optimization
   - Documentation and training materials

## Technical Considerations

### **Browser Integration**
- Maintain compatibility with Playwright/Chromium through FFI
- Implement async Rust interfaces for browser operations
- Optimize memory usage for large-scale automation

### **LLM Integration**
- Port existing LLM connectivity while adding formal constraints
- Implement verified prompt engineering with Lean4 proofs
- Add constraint-based LLM output validation

### **Performance Targets**
- **Agent Decision Speed**: 10x improvement over current Python implementation
- **Memory Usage**: 50% reduction through Rust's efficient memory management
- **Verification Time**: Sub-second formal verification for common patterns
- **Constraint Solving**: Real-time optimization for typical web automation scenarios

## Risk Mitigation

1. **Complexity Management**: Implement incremental migration with fallback to Python components
2. **Learning Curve**: Provide extensive documentation and training for the new technology stack
3. **Ecosystem Compatibility**: Maintain API compatibility and provide migration tools
4. **Performance Validation**: Continuous benchmarking against current Python implementation

This port would transform Notte from a Python-based framework into a high-performance, formally verified, and mathematically optimized web automation system, providing significant advantages in speed, safety, and reliability.

## Notes

This plan represents a complete architectural transformation that would essentially create a new generation of the Notte framework. The current Python implementation provides excellent functionality and serves as a solid foundation for understanding the requirements. The proposed Rust+LLVM+Lean4+MiniZinc stack would provide significant technical advantages but requires substantial development effort and expertise in formal methods and constraint programming. Consider this as a long-term strategic initiative rather than a short-term enhancement.

### Citations

**File:** pyproject.toml (L10-18)
```text
requires-python = ">=3.11"
dependencies = [
    "notte-core==1.4.4.dev",
    "notte-sdk==1.4.4.dev",
    "notte-browser==1.4.4.dev",
    "notte-agent==1.4.4.dev",
    "google-auth>=2.39.0",
    "toml>=0.10.2",
]
```

**File:** README.md (L22-30)
```markdown
# What is Notte?

Notte provides all the essential tools for building and deploying AI agents that interact seamlessly with the web. Our full-stack framework combines AI agents with traditional scripting for maximum efficiency - letting you script deterministic parts and use AI only when needed, cutting costs by 50%+ while improving reliability. We allow you to develop, deploy, and scale your own agents and web automations, all with a single API. Read more in our documentation [here](https://docs.notte.cc) 🔥

**Opensource Core:**
- **[Run web agents](#using-python-sdk-recommended)** → Give AI agents natural language tasks to complete on websites
- **[Structured Output](#structured-output)** → Get data in your exact format with Pydantic models
- **[Site Interactions](#scraping)** → Observe website states, scrape data and execute actions using Playwright compatible primitives and natural language commands

```

**File:** packages/notte-core/src/notte_core/ast.py (L18-246)
```python
class NotteModule(Protocol):
    Chapter: type
    Agent: type
    Session: type


class ScriptValidator(RestrictingNodeTransformer):
    """Validates that the AST only contains allowed operations"""

    # Notte-specific operations that must be present in valid scripts
    NOTTE_OPERATIONS: ClassVar[set[str]] = {
        "session.execute",
        "session.observe",
        "session.storage",
        "session.scrape",
        "session.storage.instructions",  # Allow access to storage instructions
        "notte.Session",
        "notte.SessionScript",
        "notte.Chapter",
        "notte.Agent",
        "notte.Agent.run",
        "notte.Agent.arun",
    }

    # Safe modules that can be imported in user scripts
    # These modules are considered safe because they don't provide:
    # - File system access (os, pathlib, shutil)
    # - Process/subprocess control (subprocess, multiprocessing)
    # - Network access beyond basic parsing (socket, urllib.request, http)
    # - System introspection (sys, inspect, importlib)
    # - Code execution (exec, eval, compile - handled separately)
    ALLOWED_IMPORTS: ClassVar[set[str]] = {
        # Notte ecosystem - always safe in this context
        "notte",
        "notte_browser",
        "notte_sdk",
        "notte_agent",
        "notte_core",
        # Safe third-party
        "pydantic",  # Data validation library
        "loguru",  # Logging library
        # Safe standard library modules - data processing and utilities
        "json",  # JSON parsing
        "datetime",  # Date/time handling
        "time",  # Time utilities
        "math",  # Mathematical functions
        "random",  # Random number generation
        "uuid",  # UUID generation
        "re",  # Regular expressions
        "urllib.parse",  # URL parsing only (not requests)
        "base64",  # Base64 encoding/decoding
        "hashlib",  # Cryptographic hashing
        "hmac",  # HMAC operations
        "secrets",  # Secure random generation
        "string",  # String operations
        "collections",  # Collection types
        "itertools",  # Iterator utilities
        "functools",  # Functional programming utilities
        "operator",  # Operator functions
        "copy",  # Object copying
        "decimal",  # Decimal arithmetic
        "fractions",  # Fraction arithmetic
        "statistics",  # Statistical functions
        "enum",  # Enumeration support
        "dataclasses",  # Dataclass support
        "typing",  # Type hints
        "typing_extensions",  # Extended type hints
    }

    FORBIDDEN_NODES: set[type[ast.AST]] = {
        # Dangerous operations - removed ast.Import and ast.ImportFrom to handle separately
        # ast.FunctionDef,  # Allow function definitions but validate them separately
        ast.AsyncFunctionDef,
        ast.ClassDef,
        ast.Global,
        ast.Nonlocal,
        # Allow try/except blocks to be used in scripts
        # ast.Try,
        # ast.ExceptHandler,
        ast.TryStar,
        # Advanced features that could be misused
        ast.Lambda,
        ast.GeneratorExp,
        ast.Yield,
        ast.YieldFrom,
        ast.Await,
        ast.Delete,
        ast.AugAssign,
    }

    FORBIDDEN_CALLS: set[str] = {
        "open",
        "input",
        "print",  # print might be OK depending on your needs
        "__import__",
        "exec",
        "eval",
        "compile",
        "globals",
        "locals",
        "vars",
        "dir",
        "getattr",
        "setattr",
        "delattr",
        "hasattr",
        "id",
        "hash",
        "memoryview",
    }

    @override
    def visit_Call(self, node: ast.Call) -> ast.AST:
        """Override to add custom call restrictions"""
        call_name = self._get_call_name(node)

        if call_name and call_name in self.FORBIDDEN_CALLS:
            raise SyntaxError(f"Forbidden function call: '{call_name}'")

        return super().visit_Call(node)

    def _get_call_name(self, node: ast.Call) -> str | None:
        """Extract the full call name from a Call node"""
        if isinstance(node.func, ast.Name):
            return node.func.id
        elif isinstance(node.func, ast.Attribute):
            if isinstance(node.func.value, ast.Name):
                return f"{node.func.value.id}.{node.func.attr}"
            elif isinstance(node.func.value, ast.Attribute):
                # Handle nested attributes like session.execute
                base = self._get_attr_name(node.func.value)
                return f"{base}.{node.func.attr}" if base else None
        return None

    def _get_attr_name(self, node: ast.Attribute | ast.Name | ast.expr) -> str | None:
        """Get attribute name recursively"""
        if isinstance(node, ast.Name):
            return node.id
        elif isinstance(node, ast.Attribute):
            base = self._get_attr_name(node.value)
            return f"{base}.{node.attr}" if base else None
        return None

    @override
    def visit_Attribute(self, node: ast.Attribute) -> ast.AST:
        """Override to add custom attribute access restrictions"""
        # Block access to private attributes
        if hasattr(node, "attr") and node.attr.startswith("_"):
            raise SyntaxError(f"Access to private attribute forbidden: '{node.attr}'")
        return super().visit_Attribute(node)

    @staticmethod
    def check_valid_import(name: str, import_type: Literal["import", "import from"] = "import") -> None:
        # Allow exact matches and explicitly whitelisted submodules
        allowed = name in ScriptValidator.ALLOWED_IMPORTS or any(
            name.startswith(f"{m}.") for m in ScriptValidator.ALLOWED_IMPORTS
        )
        if not allowed:
            raise SyntaxError(
                f"Import {'of' if import_type == 'import' else 'from'} '{name}' is not allowed. Allowed imports: {sorted(ScriptValidator.ALLOWED_IMPORTS)}"
            )

    @override
    def visit_Import(self, node: ast.Import) -> ast.AST:
        """Override to validate allowed imports"""
        for alias in node.names:
            ScriptValidator.check_valid_import(alias.name, import_type="import")
        return super().visit_Import(node)

    @override
    def visit_ImportFrom(self, node: ast.ImportFrom) -> ast.AST:
        """Override to validate allowed from imports"""
        if node.module is None:
            raise SyntaxError("Relative imports are not allowed")

        ScriptValidator.check_valid_import(node.module, import_type="import from")
        return super().visit_ImportFrom(node)

    @override
    def visit_FunctionDef(self, node: ast.FunctionDef) -> ast.AST:
        """Override to allow only the 'run' function"""
        if node.name != "run":
            raise SyntaxError(f"Only the 'run' function is allowed in Notte scripts, found: '{node.name}'")
        return super().visit_FunctionDef(node)

    @override
    def visit(self, node: ast.AST) -> ast.AST:
        """Override to add custom node restrictions"""
        if type(node) in self.FORBIDDEN_NODES:
            raise SyntaxError(f"Forbidden AST node in Notte script: {type(node).__name__}")
        return super().visit(node)

    @staticmethod
    def _check_run_function_exists(tree: ast.Module) -> bool:
        """Check if the AST contains a function named 'run'"""
        for node in ast.walk(tree):
            if isinstance(node, ast.FunctionDef) and node.name == "run":
                return True
        return False

    @staticmethod
    def parse_script(code_string: str) -> types.CodeType:
        found_notte_operations: set[str] = set()

        class StatefulScriptValidator(ScriptValidator):
            @override
            def visit_Call(self, node: ast.Call) -> ast.AST:
                """Override to add custom call restrictions"""
                call_name = self._get_call_name(node)
                # Track notte operations
                if call_name and call_name in self.NOTTE_OPERATIONS:
                    found_notte_operations.add(call_name)
                return super().visit_Call(node)

        # 1. Parse the AST first to check for run function
        tree = ast.parse(code_string)

        # 2. Check if run function exists
        if not ScriptValidator._check_run_function_exists(tree):
            raise MissingRunFunctionError("Script must contain a 'run' function")

        # 3. Compile with RestrictedPython validation
        code = compile_restricted(code_string, filename="<user_script.py>", mode="exec", policy=StatefulScriptValidator)  # pyright: ignore [reportUnknownVariableType]

        # 4. Validate that at least one notte operation is present
        if not found_notte_operations:
            raise ValueError(f"Script must contain at least one notte operation ({ScriptValidator.NOTTE_OPERATIONS})")
        return code  # pyright: ignore [reportUnknownVariableType]

```

**File:** packages/notte-core/src/notte_core/ast.py (L248-491)
```python
@final
class SecureScriptRunner:
    """Secure runner for notte scripts"""

    def __init__(self, notte_module: NotteModule):
        self.notte_module = notte_module

    def create_restricted_logger(self, level: str = "INFO"):
        """
        Create a restricted logger that's safe for user scripts
        """
        import sys

        from loguru import logger

        # Create a new logger instance to avoid conflicts
        user_logger = logger.bind(user_script=True)

        # Optional: Configure logger to only output to stdout/stderr
        # and prevent users from logging to files
        user_logger.remove()  # Remove default handler
        user_logger.add(  # pyright: ignore [reportUnusedCallResult]
            sys.stdout,
            level=level,
            format="<green>{time:YYYY-MM-DD HH:mm:ss}</green> | <level>{level: <8}</level> | <cyan>user_script</cyan> | <level>{message}</level>",
            colorize=True,
        )
        return user_logger

    def _is_safe_attribute(self, attr_value: Any) -> bool:
        """
        Determine if an attribute is safe to expose
        """
        # Allow classes, functions, and basic data types
        safe_types = (
            type,  # Classes
            types.FunctionType,  # Regular functions
            types.MethodType,  # Methods
            types.BuiltinFunctionType,  # Built-in functions
            types.BuiltinMethodType,  # Built-in methods
            str,
            int,
            float,
            bool,  # Basic data types
            list,
            dict,
            tuple,
            set,  # Collections
            type(None),  # None
        )

        # Block dangerous types
        dangerous_types = (
            types.ModuleType,  # Modules could contain dangerous functions
            types.CodeType,  # Code objects
            types.FrameType,  # Frame objects
        )

        if isinstance(attr_value, dangerous_types):
            return False

        if isinstance(attr_value, safe_types):
            return True

        # Allow callable objects (like classes and functions)
        if callable(attr_value):
            return True

        # Be conservative - if we're not sure, don't allow it
        return False

    def create_restricted_notte(self):
        """
        Alternative approach: Use types.SimpleNamespace for a cleaner solution
        """
        import types

        restricted_notte = types.SimpleNamespace()

        # Copy all public attributes
        for attr_name in dir(self.notte_module):
            if not attr_name.startswith("_"):  # Only public attributes
                attr_value = getattr(self.notte_module, attr_name)
                if self._is_safe_attribute(attr_value):
                    setattr(restricted_notte, attr_name, attr_value)

        return restricted_notte

    def get_safe_globals(self) -> dict[str, Any]:
        """
        Create a safe global environment for script execution
        """
        # Start with RestrictedPython's safe globals (includes safe builtins)
        restricted_globals: dict[str, Any] = safe_globals.copy()

        # Add __import__ to __builtins__ so RestrictedPython can find it
        if "__builtins__" in restricted_globals:
            if isinstance(restricted_globals["__builtins__"], dict):
                restricted_globals["__builtins__"]["__import__"] = self.safe_import
            else:
                # Convert __builtins__ module to dict and add __import__
                builtins_dict = {}
                if hasattr(restricted_globals["__builtins__"], "__dict__"):
                    builtins_dict.update(restricted_globals["__builtins__"].__dict__)  # pyright: ignore [reportUnknownMemberType]
                builtins_dict["__import__"] = self.safe_import
                restricted_globals["__builtins__"] = builtins_dict
        else:
            restricted_globals["__builtins__"] = {"__import__": self.safe_import}

        # Add our custom safe objects
        restricted_globals.update(
            {
                "notte": self.create_restricted_notte(),
                "logger": self.create_restricted_logger(),
                # Required guard functions for RestrictedPython
                "_getattr_": self.safe_getattr,
                "_getitem_": self.safe_getitem,
                "_getiter_": self.safe_getiter,
                "_write_": self.safe_write,
                # Import handling
                # Additional safe built-ins that might be useful
                "len": len,
                "str": str,
                "int": int,
                "float": float,
                "bool": bool,
                "list": list,
                "dict": dict,
                "tuple": tuple,
                "set": set,
                "min": min,
                "max": max,
                "sum": sum,
                "abs": abs,
                "round": round,
                "sorted": sorted,
                "enumerate": enumerate,
                "zip": zip,
                "range": range,
            }
        )

        return restricted_globals

    def safe_getattr(
        self, obj: Any, name: str, default: Any = None, getattr: Callable[[Any, str], Any] = getattr
    ) -> Any:
        """
        Safe attribute access guard
        """
        # Block access to dangerous attributes
        dangerous_attrs = {
            "__class__",
            "__bases__",
            "__subclasses__",
            "__mro__",
            "__globals__",
            "__code__",
            "__func__",
            "__self__",
            "__dict__",
            "__getattribute__",
            "__setattr__",
            "__delattr__",
        }

        if name in dangerous_attrs:
            raise AttributeError(f"Access to attribute '{name}' is not allowed")

        # Block access to private attributes
        if name.startswith("_"):
            raise AttributeError(f"Access to private attribute '{name}' is not allowed")

        return getattr(obj, name, default)  # pyright: ignore [reportUnknownVariableType, reportCallIssue]

    def safe_getitem(self, obj: Any, key: Any):
        """
        Safe item access guard
        """
        return obj[key]

    def safe_getiter(self, obj: Any):
        """
        Safe iterator guard
        """
        return iter(obj)

    def safe_write(self, obj: Any):
        """
        Safe write guard - controls what can be assigned to
        """
        return obj

    def safe_import(self, name: str, *args: Any, **kwargs: Any):
        """
        Safe import guard - only allow whitelisted modules
        """
        ScriptValidator.check_valid_import(name)

        return __import__(name, *args, **kwargs)

    def custom_import_guard(self, name: str, *args: Any, **kwargs: Any):
        """
        Custom import guard - block all imports except whitelisted ones
        DEPRECATED: Use safe_import instead
        """
        allowed_imports = {
            # You can add specific modules here if needed
            # 'math', 'datetime', 'json'
        }

        if name not in allowed_imports:
            raise ImportError(f"Import of '{name}' is not allowed")

        return __import__(name, *args, **kwargs)

    def run_script(self, code_string: str) -> Any:
        """
        Safely run a user script using RestrictedPython
        """
        # Compile the code with RestrictedPython
        code = ScriptValidator.parse_script(code_string)

        # Create the restricted execution environment
        restricted_globals = self.get_safe_globals()

        # Execute the compiled code
        try:
            # TODO: In production, we'd want to add proper timeout handling
            # using signal.alarm(), threading.Timer, or process-based execution
            result: Mapping[str, object] = {}
            exec(code, restricted_globals, result)

            # Call the run function if it exists
            run_ft = result.get("run")
            if run_ft is None or not callable(run_ft):
                raise MissingRunFunctionError("Script must contain a 'run' function")
            if callable(run_ft):
                return run_ft()

            return result

        except Exception:
            raise RuntimeError(f"Script execution failed: {traceback.format_exc()}")
```

**File:** packages/notte-agent/src/notte_agent/agent.py (L1-50)
```python
import datetime as dt
import traceback
import typing

from litellm import AllMessageValues
from loguru import logger
from notte_browser.session import NotteSession
from notte_browser.vault import VaultSecretsScreenshotMask
from notte_core.actions import (
    BaseAction,
    CaptchaSolveAction,
    CompletionAction,
    FormFillAction,
    GotoAction,
    HelpAction,
)
from notte_core.agent_types import AgentCompletion
from notte_core.browser.observation import ExecutionResult, Observation, TrajectoryProgress
from notte_core.common.config import NotteConfig, RaiseCondition
from notte_core.common.telemetry import track_usage
from notte_core.common.tracer import LlmUsageDictTracer
from notte_core.credentials.base import BaseVault, LocatorAttributes
from notte_core.errors.base import ErrorConfig, NotteBaseError
from notte_core.llms.engine import LLMEngine
from notte_core.profiling import profiler
from notte_core.trajectory import Trajectory
from notte_sdk.types import AgentRunRequest, AgentRunRequestDict
from typing_extensions import override

from notte_agent.common.base import BaseAgent
from notte_agent.common.conversation import Conversation
from notte_agent.common.perception import BasePerception
from notte_agent.common.prompt import BasePrompt
from notte_agent.common.types import AgentResponse
from notte_agent.common.validator import CompletionValidator
from notte_agent.errors import MaxConsecutiveFailuresError

# #########################################################
# ############### Possible improvements ###################
# #########################################################

# TODO: improve agent memory (e.g. add a memory manager with RAG)
# TODO: use tooling calling for LLM providers that support it
# TODO: file upload/download
# TODO: DIFF rendering module for DOM changes
# TODO: remove base 64 images from current state (reduce token usage)


class NotteAgent(BaseAgent):
    @track_usage("local.agent.create")
```

**File:** packages/notte-browser/src/notte_browser/session.py (L1-50)
```python
from __future__ import annotations

import asyncio
import datetime as dt
from collections.abc import Sequence
from pathlib import Path
from typing import Any, ClassVar, Literal, Unpack, overload

from litellm import BaseModel
from loguru import logger
from notte_core import enable_nest_asyncio
from notte_core.actions import (
    ActionList,
    BaseAction,
    InteractionAction,
    # ReadFileAction,
    ScrapeAction,
    ToolAction,
)
from notte_core.browser.observation import ExecutionResult, Observation
from notte_core.browser.snapshot import BrowserSnapshot
from notte_core.common.config import PerceptionType, RaiseCondition, ScreenshotType, config
from notte_core.common.logging import timeit
from notte_core.common.resource import AsyncResource, SyncResource
from notte_core.common.telemetry import track_usage
from notte_core.data.space import DataSpace, ImageData, StructuredData, TBaseModel
from notte_core.errors.actions import InvalidActionError
from notte_core.errors.base import NotteBaseError
from notte_core.errors.provider import RateLimitError
from notte_core.llms.service import LLMService
from notte_core.profiling import profiler
from notte_core.space import ActionSpace
from notte_core.storage import BaseStorage
from notte_core.trajectory import Trajectory
from notte_core.utils.webp_replay import ScreenshotReplay, WebpReplay
from notte_sdk.types import (
    CookieDict,
    ExecutionRequest,
    ExecutionRequestDict,
    PaginationParams,
    PaginationParamsDict,
    ScrapeMarkdownParamsDict,
    ScrapeParams,
    ScrapeParamsDict,
    SessionStartRequest,
    SessionStartRequestDict,
)
from pydantic import RootModel, ValidationError
from typing_extensions import override

```
