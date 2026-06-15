# Python OOP Mastery Guide

**Practical, engineering-focused, copy-paste runnable examples for mastering object-oriented programming in Python.**

This guide is written for developers who do not want “animal/cat/dog” beginner examples only. The examples use real technical scenarios: SaaS tenants, API clients, repositories, validators, configuration, domain models, descriptors, context managers, plugin systems, factories, strategies, testing, and framework-style internals.

> Target Python: **Python 3.11+** for most examples. Many concepts are timeless, but a few modern features like `typing.Self`, `dataclass(slots=True)`, `Protocol`, and advanced type hints work best on recent Python versions.

---

## How to Use This Guide

Create a practice folder:

```bash
mkdir python-oop-mastery
cd python-oop-mastery
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Run examples:

```bash
python example.py
```

Optional tools:

```bash
pip install pytest mypy ruff
```

Recommended practice style:

1. Copy one example into `example.py`.
2. Run it.
3. Modify one business rule.
4. Add one method.
5. Add one failing case.
6. Refactor the design.

---

## Table of Contents

1. OOP Mental Model in Python
2. Objects, Classes, Instances, and Namespaces
3. `self`, Instance Methods, Class Methods, Static Methods
4. Attributes, Encapsulation, Properties, Validation
5. Constructors, Named Constructors, `__new__`, `__init__`, `__post_init__`
6. Dataclasses for Real Domain Models
7. Value Objects, Entities, Identity, Immutability
8. Inheritance vs Composition
9. Polymorphism, Duck Typing, ABCs, Protocols
10. `super()`, MRO, Mixins, Cooperative Inheritance
11. Special Methods / Dunder Methods
12. Iterators, Containers, Indexing, Callable Objects
13. Context Managers and Resource Objects
14. Descriptors: The Engine Behind Properties, Methods, ORMs
15. `__slots__`, Memory, Attribute Control
16. Class Decorators and Object Registration
17. Metaclasses: When Frameworks Need Class Creation Hooks
18. Enums and Strong Domain States
19. Exceptions as OOP Design
20. Type Hints, Generics, Self Types, Protocol-Based Design
21. Design Patterns in Pythonic Style
22. SOLID Principles in Python
23. Testing OOP Code
24. OOP in Django/DRF-Style Architecture
25. Full Mini-Project: Multi-Tenant Report Cleanup Engine
26. Refactoring Checklist
27. Anti-Patterns
28. Practice Challenges
29. Interview-Level Questions
30. Reference Cheat Sheets

---

# 1. OOP Mental Model in Python

In Python, OOP is not just about writing `class`. It is about controlling **state**, **behavior**, **interfaces**, **extension points**, and **change**.

A class answers:

- What data belongs together?
- What behavior should live near that data?
- What rules must always be protected?
- How can the code be extended without breaking existing users?
- Which objects can be replaced during testing?

Python’s OOP is dynamic. Classes are objects. Functions become methods through descriptors. Attribute access is customizable. Inheritance uses C3 method resolution order. Special methods allow your objects to behave like native Python objects.

## The Practical OOP Formula

Use a class when you need at least two of these:

- state that must stay valid
- behavior connected to that state
- multiple implementations behind one interface
- lifecycle control
- dependency injection
- framework integration
- polymorphism
- reusable domain rules
- clean testing boundaries

Do **not** use a class only to group unrelated functions.

---

# 2. Objects, Classes, Instances, and Namespaces

A class is a blueprint and also a runtime object. An instance is an object created from that class. Each instance normally has its own attribute dictionary.

## Example: Tenant-aware domain object

Copy into `example.py`:

```python
class Tenant:
    platform_name = "Property Dealer SaaS"  # class attribute: shared by all tenants

    def __init__(self, tenant_id: int, name: str, plan: str):
        self.tenant_id = tenant_id          # instance attribute
        self.name = name
        self.plan = plan

    def describe(self) -> str:
        return f"{self.name} is on {self.plan} plan in {self.platform_name}"


t1 = Tenant(1, "Zameen Experts", "pro")
t2 = Tenant(2, "City Builders", "enterprise")

print(t1.describe())
print(t2.describe())

print("Class dict keys:", list(Tenant.__dict__.keys())[:8])
print("Instance dict:", t1.__dict__)
```

Key idea:

- `Tenant.platform_name` belongs to the class.
- `t1.name` belongs to one object.
- `t1.describe()` is method binding: Python passes `t1` as `self`.

## Namespace lookup order

When you access `obj.attr`, Python roughly checks:

1. data descriptors on the class
2. instance `__dict__`
3. class attributes and non-data descriptors
4. parent classes
5. `__getattr__` fallback, if defined

This lookup system is why properties, methods, ORM fields, and descriptors work.

## Dangerous class attribute mistake

```python
class BadTenant:
    users = []  # shared by every instance: usually a bug

    def add_user(self, email: str) -> None:
        self.users.append(email)


a = BadTenant()
b = BadTenant()
a.add_user("a@example.com")
b.add_user("b@example.com")

print(a.users)  # ['a@example.com', 'b@example.com']
print(b.users)  # same list
```

Correct version:

```python
class GoodTenant:
    def __init__(self) -> None:
        self.users: list[str] = []

    def add_user(self, email: str) -> None:
        self.users.append(email)


a = GoodTenant()
b = GoodTenant()
a.add_user("a@example.com")
b.add_user("b@example.com")

print(a.users)  # ['a@example.com']
print(b.users)  # ['b@example.com']
```

Rule: mutable per-object data belongs in `__init__`, not as a class attribute.

---

# 3. `self`, Instance Methods, Class Methods, Static Methods

## Instance method

Use when behavior depends on object state.

```python
class Subscription:
    def __init__(self, plan: str, active: bool):
        self.plan = plan
        self.active = active

    def can_publish_listing(self) -> bool:
        return self.active and self.plan in {"pro", "enterprise"}


sub = Subscription("pro", True)
print(sub.can_publish_listing())
```

## Class method

Use when behavior depends on the class, not a specific instance. Great for named constructors.

```python
class Money:
    def __init__(self, amount: int, currency: str):
        self.amount = amount
        self.currency = currency

    @classmethod
    def pkr(cls, amount: int) -> "Money":
        return cls(amount, "PKR")

    @classmethod
    def usd(cls, amount: int) -> "Money":
        return cls(amount, "USD")

    def __repr__(self) -> str:
        return f"Money(amount={self.amount}, currency={self.currency!r})"


print(Money.pkr(5000))
print(Money.usd(50))
```

Use `cls`, not the class name, so subclasses can reuse the constructor.

## Static method

Use when function is logically related to the class but does not need object or class state.

```python
class Slug:
    @staticmethod
    def normalize(value: str) -> str:
        return value.strip().lower().replace(" ", "-")


print(Slug.normalize(" Luxury Apartment Islamabad "))
```

Static methods are less powerful than module-level functions. Use them only when grouping improves readability.

## Choosing method type

| Need | Use |
|---|---|
| needs instance data | instance method |
| creates object from alternative input | class method |
| needs class-level configuration | class method |
| pure helper tied to concept | static method or module function |

---

# 4. Attributes, Encapsulation, Properties, Validation

Python does not force private attributes like Java or C#. Instead, it uses conventions:

- `name`: public
- `_name`: internal/protected by convention
- `__name`: name-mangled, useful to avoid subclass collision

## Practical property validation

```python
class Listing:
    def __init__(self, title: str, price: int):
        self.title = title
        self.price = price  # calls property setter

    @property
    def price(self) -> int:
        return self._price

    @price.setter
    def price(self, value: int) -> None:
        if value <= 0:
            raise ValueError("Price must be greater than zero")
        self._price = value


listing = Listing("10 Marla Plot", 15_000_000)
print(listing.price)

listing.price = 16_000_000
print(listing.price)

try:
    listing.price = -1
except ValueError as exc:
    print("Validation error:", exc)
```

## Why properties are powerful

You can start with a normal public attribute:

```python
listing.price = 100
```

Later, you can convert it to a property without changing external code:

```python
listing.price = 100  # still same API, now validation happens
```

That is Pythonic encapsulation.

## Computed property

```python
class Invoice:
    def __init__(self, subtotal: int, tax_rate: float):
        self.subtotal = subtotal
        self.tax_rate = tax_rate

    @property
    def tax(self) -> float:
        return self.subtotal * self.tax_rate

    @property
    def total(self) -> float:
        return self.subtotal + self.tax


invoice = Invoice(10_000, 0.16)
print(invoice.tax)
print(invoice.total)
```

Do not use `@property` for expensive work like database calls unless clearly documented or cached.

---

# 5. Constructors, Named Constructors, `__new__`, `__init__`, `__post_init__`

## `__init__` initializes an already-created object

```python
class ApiToken:
    def __init__(self, raw: str):
        if not raw.startswith("tok_"):
            raise ValueError("Invalid token format")
        self.raw = raw


token = ApiToken("tok_abc123")
print(token.raw)
```

## Named constructors

Use named constructors when different input formats create the same object.

```python
class DateRange:
    def __init__(self, start_day: int, end_day: int):
        if start_day > end_day:
            raise ValueError("start_day cannot be after end_day")
        self.start_day = start_day
        self.end_day = end_day

    @classmethod
    def last_days(cls, days: int) -> "DateRange":
        return cls(start_day=-days, end_day=0)

    @classmethod
    def between(cls, start_day: int, end_day: int) -> "DateRange":
        return cls(start_day, end_day)

    def __repr__(self) -> str:
        return f"DateRange(start_day={self.start_day}, end_day={self.end_day})"


print(DateRange.last_days(7))
print(DateRange.between(-30, -7))
```

## `__new__`: object creation before initialization

Most Python classes never need `__new__`. Use it for immutable subclasses or object caching.

```python
class UppercaseStr(str):
    def __new__(cls, value: str):
        return super().__new__(cls, value.upper())


name = UppercaseStr("burhan")
print(name)
print(type(name))
```

## Singleton-like cache with `__new__`

Use carefully. Dependency injection is usually better than global singletons.

```python
class TenantConfig:
    _cache: dict[int, "TenantConfig"] = {}

    def __new__(cls, tenant_id: int):
        if tenant_id not in cls._cache:
            cls._cache[tenant_id] = super().__new__(cls)
        return cls._cache[tenant_id]

    def __init__(self, tenant_id: int):
        if hasattr(self, "_initialized"):
            return
        self.tenant_id = tenant_id
        self.settings = {}
        self._initialized = True


a = TenantConfig(1)
b = TenantConfig(1)
c = TenantConfig(2)

print(a is b)  # True
print(a is c)  # False
```

---

# 6. Dataclasses for Real Domain Models

Dataclasses reduce boilerplate for data-heavy classes while still allowing methods and validation.

## Basic dataclass

```python
from dataclasses import dataclass


@dataclass
class PropertyListing:
    id: int
    title: str
    price: int
    city: str

    def is_premium(self) -> bool:
        return self.price >= 50_000_000


listing = PropertyListing(1, "Farmhouse", 80_000_000, "Islamabad")
print(listing)
print(listing.is_premium())
```

Dataclass automatically creates `__init__`, `__repr__`, and equality behavior by default.

## Validation with `__post_init__`

```python
from dataclasses import dataclass


@dataclass
class ReportCleanupConfig:
    days_before: int = 7
    batch_size: int = 300

    def __post_init__(self) -> None:
        if self.days_before < 0:
            raise ValueError("days_before cannot be negative")
        if not 1 <= self.batch_size <= 1000:
            raise ValueError("batch_size must be between 1 and 1000")


print(ReportCleanupConfig())
print(ReportCleanupConfig(days_before=10, batch_size=350))
```

## Frozen dataclass for value objects

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class TenantId:
    value: int

    def __post_init__(self) -> None:
        if self.value <= 0:
            raise ValueError("TenantId must be positive")


a = TenantId(1)
b = TenantId(1)
print(a == b)

try:
    a.value = 2
except Exception as exc:
    print(type(exc).__name__, exc)
```

## `slots=True` for memory-conscious domain objects

```python
from dataclasses import dataclass


@dataclass(slots=True)
class Finding:
    id: int
    severity: str
    title: str


finding = Finding(1, "HIGH", "SQL Injection")
print(finding)

try:
    finding.extra = "not allowed"
except AttributeError as exc:
    print("Cannot add dynamic attribute:", exc)
```

## `field(default_factory=...)` for mutable defaults

```python
from dataclasses import dataclass, field


@dataclass
class LeadPipeline:
    name: str
    leads: list[str] = field(default_factory=list)

    def add_lead(self, email: str) -> None:
        self.leads.append(email)


p1 = LeadPipeline("Dealer A")
p2 = LeadPipeline("Dealer B")
p1.add_lead("buyer@example.com")
print(p1.leads)
print(p2.leads)
```

Never use `leads: list[str] = []` in a dataclass.

---

# 7. Value Objects, Entities, Identity, Immutability

Domain-driven design uses two important object types:

- **Value Object**: equality is based on values; usually immutable.
- **Entity**: equality is based on identity; mutable lifecycle is common.

## Value object: Money

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Money:
    amount: int
    currency: str = "PKR"

    def __post_init__(self) -> None:
        if self.amount < 0:
            raise ValueError("Money cannot be negative")
        if len(self.currency) != 3:
            raise ValueError("Currency must be 3-letter ISO code")

    def add(self, other: "Money") -> "Money":
        if self.currency != other.currency:
            raise ValueError("Cannot add different currencies")
        return Money(self.amount + other.amount, self.currency)


x = Money(1000, "PKR")
y = Money(500, "PKR")
print(x.add(y))
print(x == Money(1000, "PKR"))
```

## Entity: Listing

```python
from dataclasses import dataclass, field
from enum import Enum


class ListingStatus(Enum):
    DRAFT = "draft"
    PUBLISHED = "published"
    ARCHIVED = "archived"


@dataclass
class Listing:
    id: int
    title: str
    price: int
    status: ListingStatus = field(default=ListingStatus.DRAFT)

    def publish(self) -> None:
        if self.price <= 0:
            raise ValueError("Cannot publish listing without valid price")
        self.status = ListingStatus.PUBLISHED

    def archive(self) -> None:
        self.status = ListingStatus.ARCHIVED

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Listing):
            return NotImplemented
        return self.id == other.id


listing = Listing(101, "Commercial Shop", 25_000_000)
listing.publish()
print(listing)
print(listing == Listing(101, "Different Title", 1))
```

Rule:

- Use immutable value objects to protect small business rules.
- Use entities when lifecycle and identity matter.

---

# 8. Inheritance vs Composition

Inheritance means “is-a”. Composition means “has-a” or “uses-a”.

Prefer composition until inheritance provides a clear benefit.

## Bad inheritance for payment processors

```python
class PaymentGateway:
    def pay_by_card(self):
        pass

    def pay_by_bank(self):
        pass

    def refund(self):
        pass
```

This base class forces every gateway to know every payment style.

## Better composition with small interfaces

```python
from typing import Protocol


class PaymentProcessor(Protocol):
    def charge(self, amount: int) -> str:
        ...


class StripeProcessor:
    def charge(self, amount: int) -> str:
        return f"Stripe charged {amount}"


class BankTransferProcessor:
    def charge(self, amount: int) -> str:
        return f"Bank transfer initiated for {amount}"


class CheckoutService:
    def __init__(self, processor: PaymentProcessor):
        self.processor = processor

    def checkout(self, amount: int) -> str:
        if amount <= 0:
            raise ValueError("amount must be positive")
        return self.processor.charge(amount)


print(CheckoutService(StripeProcessor()).checkout(5000))
print(CheckoutService(BankTransferProcessor()).checkout(12000))
```

The service does not care which payment processor it receives. This is polymorphism through composition.

## When inheritance is good

Inheritance is good when:

- subclasses truly are specialized versions of the parent
- parent provides stable reusable behavior
- subclasses must fit into a framework contract
- polymorphism is needed
- base class is small and intentionally designed

Example:

```python
from abc import ABC, abstractmethod


class BaseReportExporter(ABC):
    def export(self, rows: list[dict]) -> str:
        self.validate(rows)
        return self.render(rows)

    def validate(self, rows: list[dict]) -> None:
        if not rows:
            raise ValueError("Cannot export empty rows")

    @abstractmethod
    def render(self, rows: list[dict]) -> str:
        raise NotImplementedError


class CSVExporter(BaseReportExporter):
    def render(self, rows: list[dict]) -> str:
        headers = rows[0].keys()
        lines = [",".join(headers)]
        for row in rows:
            lines.append(",".join(str(row[h]) for h in headers))
        return "\n".join(lines)


rows = [{"id": 1, "severity": "HIGH"}, {"id": 2, "severity": "LOW"}]
print(CSVExporter().export(rows))
```

This is the Template Method pattern.

---

# 9. Polymorphism, Duck Typing, ABCs, Protocols

Polymorphism means one piece of code can work with different object types through a common behavior.

Python supports:

- duck typing
- abstract base classes
- structural typing with `Protocol`

## Duck typing

```python
class EmailNotifier:
    def send(self, message: str) -> None:
        print(f"EMAIL: {message}")


class SMSNotifier:
    def send(self, message: str) -> None:
        print(f"SMS: {message}")


def notify_admin(notifier, message: str) -> None:
    notifier.send(message)


notify_admin(EmailNotifier(), "Report cleanup completed")
notify_admin(SMSNotifier(), "Tenant switched successfully")
```

If it has `.send()`, it works.

## Abstract base class

Use ABC when you want runtime enforcement.

```python
from abc import ABC, abstractmethod


class Storage(ABC):
    @abstractmethod
    def save(self, key: str, data: bytes) -> None:
        raise NotImplementedError

    @abstractmethod
    def read(self, key: str) -> bytes:
        raise NotImplementedError


class InMemoryStorage(Storage):
    def __init__(self) -> None:
        self._data: dict[str, bytes] = {}

    def save(self, key: str, data: bytes) -> None:
        self._data[key] = data

    def read(self, key: str) -> bytes:
        return self._data[key]


store = InMemoryStorage()
store.save("report-1", b"hello")
print(store.read("report-1"))
```

## Protocol

Use Protocol when you care about shape, not inheritance.

```python
from typing import Protocol


class Logger(Protocol):
    def info(self, message: str) -> None:
        ...


class ConsoleLogger:
    def info(self, message: str) -> None:
        print("INFO:", message)


class ReportJob:
    def __init__(self, logger: Logger):
        self.logger = logger

    def run(self) -> None:
        self.logger.info("Job started")
        self.logger.info("Job completed")


ReportJob(ConsoleLogger()).run()
```

No inheritance needed. Static type checkers still understand the contract.

---

# 10. `super()`, MRO, Mixins, Cooperative Inheritance

Python supports multiple inheritance. Method lookup follows MRO: Method Resolution Order.

## Inspect MRO

```python
class A:
    pass

class B(A):
    pass

class C(A):
    pass

class D(B, C):
    pass

print(D.__mro__)
```

## Why `super()` is not “call parent” only

`super()` means: call the next implementation in the MRO.

```python
class Base:
    def process(self) -> None:
        print("Base process")


class AuditMixin(Base):
    def process(self) -> None:
        print("Audit before")
        super().process()
        print("Audit after")


class MetricsMixin(Base):
    def process(self) -> None:
        print("Metrics before")
        super().process()
        print("Metrics after")


class Job(AuditMixin, MetricsMixin, Base):
    pass


print(Job.__mro__)
Job().process()
```

Output order shows the MRO chain.

## Cooperative `__init__`

Every class in multiple inheritance should accept `**kwargs`, consume what it needs, and call `super()`.

```python
class TimestampMixin:
    def __init__(self, *, created_by: str, **kwargs):
        super().__init__(**kwargs)
        self.created_by = created_by


class SoftDeleteMixin:
    def __init__(self, *, deleted: bool = False, **kwargs):
        super().__init__(**kwargs)
        self.deleted = deleted


class ModelBase:
    def __init__(self, *, id: int, **kwargs):
        super().__init__(**kwargs)
        self.id = id


class Report(TimestampMixin, SoftDeleteMixin, ModelBase):
    def __init__(self, *, title: str, **kwargs):
        super().__init__(**kwargs)
        self.title = title


report = Report(id=1, title="WAS Report", created_by="admin")
print(report.__dict__)
print(Report.__mro__)
```

This style is common in frameworks and mixin-heavy code.

## Mixin rules

Good mixins:

- are small
- add one capability
- do not require too much hidden state
- call `super()` when overriding cooperative methods
- are named with `Mixin`

Bad mixins:

- contain business-heavy logic
- depend on many attributes that are not obvious
- create confusing inheritance chains

---

# 11. Special Methods / Dunder Methods

Special methods let your object behave like built-in Python types.

## `__repr__` and `__str__`

```python
class Tenant:
    def __init__(self, id: int, name: str):
        self.id = id
        self.name = name

    def __repr__(self) -> str:
        return f"Tenant(id={self.id!r}, name={self.name!r})"

    def __str__(self) -> str:
        return self.name


t = Tenant(1, "Prime Properties")
print(repr(t))
print(str(t))
print(t)
```

Rule:

- `__repr__`: developer/debugging representation
- `__str__`: user-friendly representation

## Equality and hashing

```python
class UserId:
    def __init__(self, value: int):
        self.value = value

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, UserId):
            return NotImplemented
        return self.value == other.value

    def __hash__(self) -> int:
        return hash(self.value)

    def __repr__(self) -> str:
        return f"UserId({self.value})"


users = {UserId(1), UserId(1), UserId(2)}
print(users)
```

If objects are mutable, be careful with `__hash__`. Hashable objects should not change fields involved in their hash.

## Ordering

```python
from functools import total_ordering


@total_ordering
class Severity:
    _rank = {"LOW": 1, "MEDIUM": 2, "HIGH": 3, "CRITICAL": 4}

    def __init__(self, name: str):
        if name not in self._rank:
            raise ValueError("Invalid severity")
        self.name = name

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Severity):
            return NotImplemented
        return self._rank[self.name] == self._rank[other.name]

    def __lt__(self, other: "Severity") -> bool:
        return self._rank[self.name] < self._rank[other.name]

    def __repr__(self) -> str:
        return f"Severity({self.name!r})"


items = [Severity("HIGH"), Severity("LOW"), Severity("CRITICAL")]
print(sorted(items))
print(Severity("CRITICAL") > Severity("HIGH"))
```

## Numeric behavior

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class StorageSize:
    bytes: int

    @classmethod
    def mb(cls, value: int) -> "StorageSize":
        return cls(value * 1024 * 1024)

    def __add__(self, other: "StorageSize") -> "StorageSize":
        return StorageSize(self.bytes + other.bytes)

    def __lt__(self, other: "StorageSize") -> bool:
        return self.bytes < other.bytes

    def __str__(self) -> str:
        return f"{self.bytes / 1024 / 1024:.2f} MB"


a = StorageSize.mb(50)
b = StorageSize.mb(75)
print(a + b)
print(a < b)
```

---

# 12. Iterators, Containers, Indexing, Callable Objects

## Custom collection

```python
from dataclasses import dataclass


@dataclass
class Report:
    id: int
    severity: str


class ReportBatch:
    def __init__(self, reports: list[Report]):
        self._reports = reports

    def __len__(self) -> int:
        return len(self._reports)

    def __iter__(self):
        return iter(self._reports)

    def __getitem__(self, index: int) -> Report:
        return self._reports[index]

    def __contains__(self, report: Report) -> bool:
        return report in self._reports

    def critical(self) -> list[Report]:
        return [r for r in self._reports if r.severity == "CRITICAL"]


batch = ReportBatch([
    Report(1, "LOW"),
    Report(2, "CRITICAL"),
    Report(3, "HIGH"),
])

print(len(batch))
print(batch[0])
for report in batch:
    print(report)
print(batch.critical())
```

## Callable object

Callable objects are useful when a function needs configuration and state.

```python
class RetryPolicy:
    def __init__(self, max_attempts: int):
        self.max_attempts = max_attempts

    def __call__(self, func, *args, **kwargs):
        last_error = None
        for attempt in range(1, self.max_attempts + 1):
            try:
                print(f"Attempt {attempt}")
                return func(*args, **kwargs)
            except Exception as exc:
                last_error = exc
        raise last_error


def unstable_api_call():
    print("Calling API")
    return "OK"


retry = RetryPolicy(max_attempts=3)
print(retry(unstable_api_call))
```

## Real validator object

```python
class PasswordPolicy:
    def __init__(self, min_length: int, require_digit: bool):
        self.min_length = min_length
        self.require_digit = require_digit

    def __call__(self, password: str) -> bool:
        if len(password) < self.min_length:
            return False
        if self.require_digit and not any(ch.isdigit() for ch in password):
            return False
        return True


policy = PasswordPolicy(min_length=8, require_digit=True)
print(policy("hello"))
print(policy("hello123"))
```

---

# 13. Context Managers and Resource Objects

A context manager controls setup and cleanup using `with`.

## Basic context manager class

```python
class ManagedConnection:
    def __init__(self, name: str):
        self.name = name
        self.connected = False

    def __enter__(self):
        self.connected = True
        print(f"Connected to {self.name}")
        return self

    def execute(self, query: str) -> None:
        if not self.connected:
            raise RuntimeError("Not connected")
        print(f"Executing: {query}")

    def __exit__(self, exc_type, exc, traceback):
        self.connected = False
        print(f"Disconnected from {self.name}")
        return False  # do not suppress exceptions


with ManagedConnection("report-db") as conn:
    conn.execute("SELECT * FROM reports")
```

## Transaction-style unit of work

```python
class UnitOfWork:
    def __enter__(self):
        print("BEGIN")
        return self

    def commit(self) -> None:
        print("COMMIT")

    def rollback(self) -> None:
        print("ROLLBACK")

    def __exit__(self, exc_type, exc, traceback):
        if exc_type:
            self.rollback()
        else:
            self.commit()
        return False


try:
    with UnitOfWork():
        print("Update reports")
        print("Archive deleted reports")
except Exception:
    pass
```

Use context managers for:

- files
- database transactions
- locks
- API sessions
- temporary settings
- timing/profiling
- resource cleanup

---

# 14. Descriptors: The Engine Behind Properties, Methods, ORMs

Descriptors customize attribute access. Any object with `__get__`, `__set__`, or `__delete__` can be a descriptor.

Properties, methods, classmethods, staticmethods, ORM fields, validation fields, and many framework internals depend on this idea.

## Simple validation descriptor

```python
class PositiveInteger:
    def __set_name__(self, owner, name):
        self.public_name = name
        self.private_name = f"_{name}"

    def __get__(self, instance, owner):
        if instance is None:
            return self
        return getattr(instance, self.private_name)

    def __set__(self, instance, value):
        if not isinstance(value, int):
            raise TypeError(f"{self.public_name} must be an integer")
        if value <= 0:
            raise ValueError(f"{self.public_name} must be positive")
        setattr(instance, self.private_name, value)


class Listing:
    price = PositiveInteger()
    area_sqft = PositiveInteger()

    def __init__(self, title: str, price: int, area_sqft: int):
        self.title = title
        self.price = price
        self.area_sqft = area_sqft


listing = Listing("Apartment", 20_000_000, 1200)
print(listing.price)

try:
    listing.area_sqft = -5
except ValueError as exc:
    print(exc)
```

## Mini ORM-style field descriptor

```python
class Field:
    def __init__(self, *, required: bool = False, default=None):
        self.required = required
        self.default = default

    def __set_name__(self, owner, name):
        self.name = name
        self.private_name = f"_{name}"

    def __get__(self, instance, owner):
        if instance is None:
            return self
        return getattr(instance, self.private_name, self.default)

    def __set__(self, instance, value):
        if self.required and value is None:
            raise ValueError(f"{self.name} is required")
        setattr(instance, self.private_name, value)


class Model:
    @classmethod
    def fields(cls) -> list[str]:
        return [name for name, value in cls.__dict__.items() if isinstance(value, Field)]

    def to_dict(self) -> dict:
        return {name: getattr(self, name) for name in self.fields()}


class Tenant(Model):
    id = Field(required=True)
    name = Field(required=True)
    plan = Field(default="free")

    def __init__(self, id: int, name: str, plan: str | None = None):
        self.id = id
        self.name = name
        if plan is not None:
            self.plan = plan


tenant = Tenant(1, "ABC Properties", "pro")
print(Tenant.fields())
print(tenant.to_dict())
```

This is a simplified version of the idea behind many ORMs and form libraries.

---

# 15. `__slots__`, Memory, Attribute Control

By default, most Python objects store attributes in `__dict__`. `__slots__` removes that dictionary and restricts allowed attributes.

## Basic slots

```python
class Point:
    __slots__ = ("x", "y")

    def __init__(self, x: int, y: int):
        self.x = x
        self.y = y


p = Point(1, 2)
print(p.x, p.y)

try:
    p.z = 3
except AttributeError as exc:
    print(exc)
```

## When to use slots

Use `__slots__` when:

- you create many small objects
- memory matters
- you want to prevent accidental attributes
- you want dataclass domain models with `slots=True`

Do not use `__slots__` everywhere. It can make debugging and multiple inheritance more complex.

---

# 16. Class Decorators and Object Registration

Class decorators modify or register classes after creation.

## Plugin registry

```python
EXPORTERS: dict[str, type] = {}


def register_exporter(name: str):
    def decorator(cls):
        EXPORTERS[name] = cls
        return cls
    return decorator


class Exporter:
    def export(self, rows: list[dict]) -> str:
        raise NotImplementedError


@register_exporter("json")
class JSONExporter(Exporter):
    def export(self, rows: list[dict]) -> str:
        import json
        return json.dumps(rows)


@register_exporter("plain")
class PlainExporter(Exporter):
    def export(self, rows: list[dict]) -> str:
        return "\n".join(str(row) for row in rows)


def create_exporter(name: str) -> Exporter:
    try:
        cls = EXPORTERS[name]
    except KeyError:
        raise ValueError(f"Unknown exporter: {name}")
    return cls()


rows = [{"id": 1}, {"id": 2}]
print(create_exporter("json").export(rows))
print(create_exporter("plain").export(rows))
print(EXPORTERS)
```

This pattern appears in task runners, serializers, payment gateways, command handlers, and frameworks.

---

# 17. Metaclasses: When Frameworks Need Class Creation Hooks

A metaclass customizes class creation. Most application code does not need metaclasses. Framework code sometimes does.

Before using a metaclass, consider:

- class decorator
- descriptor
- `__init_subclass__`
- explicit registry

## `__init_subclass__`: simpler than metaclasses

```python
class Job:
    registry: dict[str, type["Job"]] = {}
    job_name: str | None = None

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        if cls.job_name:
            Job.registry[cls.job_name] = cls

    def run(self) -> None:
        raise NotImplementedError


class DeleteReportJob(Job):
    job_name = "delete_reports"

    def run(self) -> None:
        print("Deleting reports")


class SyncTenantJob(Job):
    job_name = "sync_tenant"

    def run(self) -> None:
        print("Syncing tenant")


print(Job.registry)
Job.registry["delete_reports"]().run()
```

## Practical metaclass example

```python
class RequireRunMethod(type):
    def __new__(mcls, name, bases, namespace):
        cls = super().__new__(mcls, name, bases, namespace)
        if name != "BaseTask" and "run" not in namespace:
            raise TypeError(f"{name} must define run()")
        return cls


class BaseTask(metaclass=RequireRunMethod):
    pass


class GoodTask(BaseTask):
    def run(self) -> None:
        print("Running")


GoodTask().run()

try:
    class BadTask(BaseTask):
        pass
except TypeError as exc:
    print(exc)
```

Metaclasses are powerful but can make code difficult. Use only when class creation itself needs rules.

---

# 18. Enums and Strong Domain States

Enums prevent invalid string states and improve readability.

```python
from enum import Enum


class ReportType(Enum):
    WAS_WEBAPP_REPORT = "WAS_WEBAPP_REPORT"
    VULNERABILITY_REPORT = "VULNERABILITY_REPORT"


class ReportStatus(Enum):
    NEW = "new"
    DELETED_FROM_VENDOR = "deleted_from_vendor"
    ARCHIVED_LOCALLY = "archived_locally"
    FAILED = "failed"


class Report:
    def __init__(self, id: int, report_type: ReportType):
        self.id = id
        self.report_type = report_type
        self.status = ReportStatus.NEW

    def archive(self) -> None:
        self.status = ReportStatus.ARCHIVED_LOCALLY


report = Report(1, ReportType.WAS_WEBAPP_REPORT)
report.archive()
print(report.report_type.value)
print(report.status)
```

Avoid magic strings like:

```python
status = "archivedd"  # typo not caught
```

Use enums when values belong to a limited domain vocabulary.

---

# 19. Exceptions as OOP Design

Custom exceptions communicate failure type clearly.

## Domain exceptions

```python
class DomainError(Exception):
    """Base class for domain/business errors."""


class TenantNotFound(DomainError):
    def __init__(self, tenant: str):
        super().__init__(f"Tenant not found: {tenant}")
        self.tenant = tenant


class InvalidReportState(DomainError):
    pass


class Report:
    def __init__(self, id: int, archived: bool = False):
        self.id = id
        self.archived = archived

    def delete_from_vendor(self) -> None:
        if self.archived:
            raise InvalidReportState("Archived report cannot be deleted from vendor")
        print(f"Deleting report {self.id} from vendor")


try:
    Report(1, archived=True).delete_from_vendor()
except DomainError as exc:
    print("Business error:", exc)
```

## Exception wrapping for infrastructure

```python
class VendorAPIError(Exception):
    pass


class ReportDeleteFailed(Exception):
    def __init__(self, report_id: int, original: Exception):
        super().__init__(f"Failed to delete report {report_id}: {original}")
        self.report_id = report_id
        self.original = original


def vendor_delete(report_id: int) -> None:
    raise VendorAPIError("HTTP 500")


try:
    vendor_delete(123)
except VendorAPIError as exc:
    raise ReportDeleteFailed(123, exc) from exc
```

Use `raise ... from exc` to preserve the original cause.

---

# 20. Type Hints, Generics, Self Types, Protocol-Based Design

Type hints make OOP design clearer and safer.

## Generic repository

```python
from dataclasses import dataclass
from typing import Generic, TypeVar


T = TypeVar("T")


class Repository(Generic[T]):
    def __init__(self):
        self._items: dict[int, T] = {}

    def add(self, id: int, item: T) -> None:
        self._items[id] = item

    def get(self, id: int) -> T:
        return self._items[id]

    def all(self) -> list[T]:
        return list(self._items.values())


@dataclass
class Tenant:
    id: int
    name: str


tenants = Repository[Tenant]()
tenants.add(1, Tenant(1, "ABC"))
print(tenants.get(1).name)
```

## `Self` for fluent APIs

```python
from typing import Self


class QueryBuilder:
    def __init__(self):
        self._filters: list[str] = []
        self._limit: int | None = None

    def where(self, condition: str) -> Self:
        self._filters.append(condition)
        return self

    def limit(self, value: int) -> Self:
        self._limit = value
        return self

    def build(self) -> str:
        query = "SELECT * FROM reports"
        if self._filters:
            query += " WHERE " + " AND ".join(self._filters)
        if self._limit is not None:
            query += f" LIMIT {self._limit}"
        return query


query = QueryBuilder().where("archived = false").where("type = 'WAS'").limit(100).build()
print(query)
```

## Runtime-checkable Protocol

```python
from typing import Protocol, runtime_checkable


@runtime_checkable
class Serializable(Protocol):
    def to_dict(self) -> dict:
        ...


class User:
    def to_dict(self) -> dict:
        return {"name": "Burhan"}


u = User()
print(isinstance(u, Serializable))
```

Use runtime-checkable protocols sparingly. Normal protocols are mainly for static type checking.

---

# 21. Design Patterns in Pythonic Style

Patterns are not about memorizing names. They are about controlling change.

## Factory Pattern

Use a factory when object creation varies by config/input.

```python
from typing import Protocol


class Notifier(Protocol):
    def send(self, message: str) -> None:
        ...


class EmailNotifier:
    def send(self, message: str) -> None:
        print("EMAIL:", message)


class SlackNotifier:
    def send(self, message: str) -> None:
        print("SLACK:", message)


class NotifierFactory:
    _registry = {
        "email": EmailNotifier,
        "slack": SlackNotifier,
    }

    @classmethod
    def create(cls, kind: str) -> Notifier:
        try:
            return cls._registry[kind]()
        except KeyError:
            raise ValueError(f"Unknown notifier: {kind}")


notifier = NotifierFactory.create("email")
notifier.send("Cleanup finished")
```

## Strategy Pattern

Use strategy when algorithm varies.

```python
from typing import Protocol


class PricingStrategy(Protocol):
    def calculate(self, base_price: int) -> int:
        ...


class FreePlanPricing:
    def calculate(self, base_price: int) -> int:
        return base_price


class ProPlanPricing:
    def calculate(self, base_price: int) -> int:
        return int(base_price * 0.9)


class EnterprisePricing:
    def calculate(self, base_price: int) -> int:
        return int(base_price * 0.75)


class Checkout:
    def __init__(self, strategy: PricingStrategy):
        self.strategy = strategy

    def total(self, base_price: int) -> int:
        return self.strategy.calculate(base_price)


print(Checkout(FreePlanPricing()).total(1000))
print(Checkout(ProPlanPricing()).total(1000))
print(Checkout(EnterprisePricing()).total(1000))
```

## Adapter Pattern

Use adapter when external API shape does not match your internal interface.

```python
class LegacySMSClient:
    def send_text(self, phone: str, body: str) -> bool:
        print(f"Legacy SMS to {phone}: {body}")
        return True


class SMSNotifierAdapter:
    def __init__(self, client: LegacySMSClient, phone: str):
        self.client = client
        self.phone = phone

    def send(self, message: str) -> None:
        success = self.client.send_text(self.phone, message)
        if not success:
            raise RuntimeError("SMS failed")


notifier = SMSNotifierAdapter(LegacySMSClient(), "+920000000")
notifier.send("Your report is ready")
```

## Decorator Pattern as Object Wrapper

```python
from typing import Protocol


class ApiClient(Protocol):
    def get(self, path: str) -> dict:
        ...


class RealApiClient:
    def get(self, path: str) -> dict:
        print(f"HTTP GET {path}")
        return {"ok": True}


class LoggingApiClient:
    def __init__(self, wrapped: ApiClient):
        self.wrapped = wrapped

    def get(self, path: str) -> dict:
        print("Before request")
        result = self.wrapped.get(path)
        print("After request")
        return result


client = LoggingApiClient(RealApiClient())
print(client.get("/reports"))
```

## Command Pattern

Commands turn actions into objects.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class DeleteReportCommand:
    report_id: int
    requested_by: str


class DeleteReportHandler:
    def handle(self, command: DeleteReportCommand) -> None:
        print(f"Deleting report {command.report_id} requested by {command.requested_by}")


handler = DeleteReportHandler()
handler.handle(DeleteReportCommand(report_id=55, requested_by="admin"))
```

## Observer / Event Pattern

```python
from dataclasses import dataclass
from typing import Protocol


@dataclass(frozen=True)
class ReportArchived:
    report_id: int


class EventHandler(Protocol):
    def handle(self, event: object) -> None:
        ...


class EmailAuditHandler:
    def handle(self, event: object) -> None:
        print(f"Email audit: {event}")


class EventBus:
    def __init__(self):
        self._handlers: dict[type, list[EventHandler]] = {}

    def subscribe(self, event_type: type, handler: EventHandler) -> None:
        self._handlers.setdefault(event_type, []).append(handler)

    def publish(self, event: object) -> None:
        for handler in self._handlers.get(type(event), []):
            handler.handle(event)


bus = EventBus()
bus.subscribe(ReportArchived, EmailAuditHandler())
bus.publish(ReportArchived(report_id=10))
```

---

# 22. SOLID Principles in Python

## S: Single Responsibility Principle

A class should have one reason to change.

Bad:

```python
class ReportService:
    def fetch_reports(self): ...
    def delete_from_qualys(self): ...
    def render_html_email(self): ...
    def send_email(self): ...
    def write_csv(self): ...
```

Better:

```python
class ReportRepository: ...
class QualysClient: ...
class ReportCleanupService: ...
class EmailRenderer: ...
class EmailSender: ...
```

## O: Open/Closed Principle

Open for extension, closed for modification.

```python
from typing import Protocol


class Filter(Protocol):
    def apply(self, items: list[dict]) -> list[dict]:
        ...


class SeverityFilter:
    def __init__(self, severity: str):
        self.severity = severity

    def apply(self, items: list[dict]) -> list[dict]:
        return [item for item in items if item["severity"] == self.severity]


class TenantFilter:
    def __init__(self, tenant: str):
        self.tenant = tenant

    def apply(self, items: list[dict]) -> list[dict]:
        return [item for item in items if item["tenant"] == self.tenant]


class ReportSearch:
    def __init__(self, filters: list[Filter]):
        self.filters = filters

    def execute(self, items: list[dict]) -> list[dict]:
        for filter_ in self.filters:
            items = filter_.apply(items)
        return items


items = [
    {"id": 1, "severity": "HIGH", "tenant": "A"},
    {"id": 2, "severity": "LOW", "tenant": "A"},
    {"id": 3, "severity": "HIGH", "tenant": "B"},
]

search = ReportSearch([SeverityFilter("HIGH"), TenantFilter("A")])
print(search.execute(items))
```

## L: Liskov Substitution Principle

A subclass should be usable wherever the parent is expected.

Bad:

```python
class Bird:
    def fly(self):
        print("Flying")

class Penguin(Bird):
    def fly(self):
        raise RuntimeError("Penguins cannot fly")
```

Better design interfaces around behavior:

```python
class Flyer:
    def fly(self):
        print("Flying")

class Walker:
    def walk(self):
        print("Walking")
```

## I: Interface Segregation Principle

Do not force classes to implement methods they do not need.

Use small Protocols:

```python
from typing import Protocol


class Reader(Protocol):
    def read(self, key: str) -> bytes: ...


class Writer(Protocol):
    def write(self, key: str, data: bytes) -> None: ...
```

## D: Dependency Inversion Principle

High-level policy should depend on abstractions, not concrete details.

```python
from typing import Protocol


class ReportClient(Protocol):
    def delete(self, report_id: int) -> bool:
        ...


class CleanupService:
    def __init__(self, client: ReportClient):
        self.client = client

    def cleanup(self, ids: list[int]) -> int:
        deleted = 0
        for id_ in ids:
            if self.client.delete(id_):
                deleted += 1
        return deleted


class FakeReportClient:
    def delete(self, report_id: int) -> bool:
        return report_id % 2 == 0


print(CleanupService(FakeReportClient()).cleanup([1, 2, 3, 4]))
```

---

# 23. Testing OOP Code

Good OOP makes testing easier because dependencies can be replaced.

## Testable service design

Save as `cleanup.py`:

```python
from typing import Protocol


class ReportClient(Protocol):
    def delete(self, report_id: int) -> bool:
        ...


class CleanupService:
    def __init__(self, client: ReportClient):
        self.client = client

    def cleanup(self, ids: list[int]) -> list[int]:
        success: list[int] = []
        for report_id in ids:
            if self.client.delete(report_id):
                success.append(report_id)
        return success
```

Save as `test_cleanup.py`:

```python
from cleanup import CleanupService


class FakeClient:
    def __init__(self, success_ids: set[int]):
        self.success_ids = success_ids
        self.called_with: list[int] = []

    def delete(self, report_id: int) -> bool:
        self.called_with.append(report_id)
        return report_id in self.success_ids


def test_cleanup_returns_successful_ids():
    client = FakeClient({2, 3})
    service = CleanupService(client)

    result = service.cleanup([1, 2, 3])

    assert result == [2, 3]
    assert client.called_with == [1, 2, 3]
```

Run:

```bash
pytest -q
```

## Mocking with unittest.mock

```python
from unittest.mock import Mock


class BillingService:
    def __init__(self, payment_client):
        self.payment_client = payment_client

    def charge_monthly(self, user_id: int, amount: int) -> str:
        transaction_id = self.payment_client.charge(user_id=user_id, amount=amount)
        return f"charged:{transaction_id}"


payment_client = Mock()
payment_client.charge.return_value = "txn_123"

service = BillingService(payment_client)
print(service.charge_monthly(1, 5000))

payment_client.charge.assert_called_once_with(user_id=1, amount=5000)
```

## Testing design smell

If you need to patch many internals, your class may be doing too much.

Better:

- inject dependencies
- separate business rules from infrastructure
- keep constructors simple
- make pure domain methods easy to test

---

# 24. OOP in Django/DRF-Style Architecture

Even if Django models are active records, you can still use clean OOP around them.

## Problem: fat view / fat task

Bad style:

```python
# Pseudo-code only

def delete_reports_task(params):
    # parse params
    # query database
    # call external API
    # parse API result
    # update local DB
    # send email
    # log everything
    pass
```

This is hard to test and risky to change.

## Better architecture

Use dedicated objects:

```python
from dataclasses import dataclass
from typing import Protocol


@dataclass(frozen=True)
class CleanupParams:
    days_before: int
    for_days: int
    batch_size: int
    tenant: str | None = None


@dataclass(frozen=True)
class ReportRecord:
    local_id: int
    vendor_id: int
    tenant: str


class ReportRepository(Protocol):
    def find_candidates(self, params: CleanupParams) -> list[ReportRecord]: ...
    def archive(self, local_ids: list[int]) -> None: ...


class VendorReportClient(Protocol):
    def delete_many(self, vendor_ids: list[int]) -> set[int]: ...


class CleanupLogger(Protocol):
    def info(self, message: str) -> None: ...
    def warning(self, message: str) -> None: ...


class ReportCleanupService:
    def __init__(self, repo: ReportRepository, client: VendorReportClient, logger: CleanupLogger):
        self.repo = repo
        self.client = client
        self.logger = logger

    def run(self, params: CleanupParams) -> None:
        reports = self.repo.find_candidates(params)
        self.logger.info(f"Found {len(reports)} reports")

        for batch in self._chunks(reports, params.batch_size):
            vendor_ids = [r.vendor_id for r in batch]
            local_ids = [r.local_id for r in batch]

            deleted_vendor_ids = self.client.delete_many(vendor_ids)
            missing = set(vendor_ids) - deleted_vendor_ids
            if missing:
                self.logger.warning(f"Vendor did not confirm: {sorted(missing)}")

            self.repo.archive(local_ids)
            self.logger.info(f"Archived local reports: {local_ids}")

    @staticmethod
    def _chunks(items: list[ReportRecord], size: int):
        for index in range(0, len(items), size):
            yield items[index:index + size]
```

Benefits:

- Repository handles database.
- Client handles external API.
- Service handles business workflow.
- Logger is injected.
- Tests can use fake repo/client.

## DRF serializer vs domain object

Do not put all business logic in serializers. A serializer validates API shape. A domain/service object enforces business workflow.

Good split:

```python
class CreateListingSerializer:
    """Validates request payload."""


class ListingService:
    """Creates listing using business rules."""
```

## Django model methods

Model methods are good for behavior tightly connected to one row:

```python
class Report:
    def can_archive(self) -> bool:
        return not self.archieved

    def mark_archived(self) -> None:
        if not self.can_archive():
            return
        self.archieved = True
```

Services are better for workflows involving many models, APIs, transactions, and notifications.

---

# 25. Full Mini-Project: Multi-Tenant Report Cleanup Engine

This complete example is framework-free but designed like a real backend service. Copy into `mini_project.py` and run.

```python
from __future__ import annotations

from dataclasses import dataclass
from enum import Enum
from typing import Protocol


class ReportType(Enum):
    WAS_WEBAPP_REPORT = "WAS_WEBAPP_REPORT"
    VULNERABILITY_REPORT = "VULNERABILITY_REPORT"


@dataclass(frozen=True)
class CleanupParams:
    days_before: int = 7
    for_days: int = 7
    batch_size: int = 300
    tenant: str | None = None

    def __post_init__(self) -> None:
        if self.days_before < 0:
            raise ValueError("days_before cannot be negative")
        if self.for_days <= 0:
            raise ValueError("for_days must be positive")
        if not 1 <= self.batch_size <= 1000:
            raise ValueError("batch_size must be between 1 and 1000")


@dataclass
class ReportRecord:
    local_id: int
    vendor_id: int
    tenant: str
    report_type: ReportType
    archived: bool = False

    def mark_archived(self) -> None:
        self.archived = True


class ReportRepository(Protocol):
    def find_candidates(self, params: CleanupParams) -> list[ReportRecord]:
        ...

    def archive(self, local_ids: list[int]) -> None:
        ...


class VendorReportClient(Protocol):
    def delete_many(self, vendor_ids: list[int]) -> set[int]:
        ...


class Logger(Protocol):
    def info(self, message: str) -> None:
        ...

    def warning(self, message: str) -> None:
        ...


class ConsoleLogger:
    def info(self, message: str) -> None:
        print("INFO:", message)

    def warning(self, message: str) -> None:
        print("WARNING:", message)


class InMemoryReportRepository:
    def __init__(self, reports: list[ReportRecord]):
        self.reports = reports

    def find_candidates(self, params: CleanupParams) -> list[ReportRecord]:
        results = [
            report for report in self.reports
            if not report.archived
            and report.report_type == ReportType.WAS_WEBAPP_REPORT
        ]
        if params.tenant:
            results = [report for report in results if report.tenant == params.tenant]
        return results

    def archive(self, local_ids: list[int]) -> None:
        local_id_set = set(local_ids)
        for report in self.reports:
            if report.local_id in local_id_set:
                report.mark_archived()


class FakeQualysClient:
    def __init__(self, fail_vendor_ids: set[int] | None = None):
        self.fail_vendor_ids = fail_vendor_ids or set()

    def delete_many(self, vendor_ids: list[int]) -> set[int]:
        print(f"Calling vendor delete API for: {vendor_ids}")
        return {vendor_id for vendor_id in vendor_ids if vendor_id not in self.fail_vendor_ids}


class ReportCleanupService:
    def __init__(self, repo: ReportRepository, client: VendorReportClient, logger: Logger):
        self.repo = repo
        self.client = client
        self.logger = logger

    def run(self, params: CleanupParams) -> None:
        reports = self.repo.find_candidates(params)
        self.logger.info(f"Found {len(reports)} reports selected for local archive")

        for batch in self._chunks(reports, params.batch_size):
            vendor_ids = [report.vendor_id for report in batch]
            local_ids = [report.local_id for report in batch]

            success_vendor_ids = self.client.delete_many(vendor_ids)
            missing = set(vendor_ids) - success_vendor_ids

            if missing:
                self.logger.warning(
                    f"{len(missing)} vendor IDs were not returned in success response, "
                    f"but local reports will still be archived: {sorted(missing)}"
                )

            self.repo.archive(local_ids)
            self.logger.info(f"Archived local report IDs: {local_ids}")

    @staticmethod
    def _chunks(items: list[ReportRecord], size: int):
        for index in range(0, len(items), size):
            yield items[index:index + size]


if __name__ == "__main__":
    reports = [
        ReportRecord(local_id=1, vendor_id=101, tenant="A", report_type=ReportType.WAS_WEBAPP_REPORT),
        ReportRecord(local_id=2, vendor_id=102, tenant="A", report_type=ReportType.WAS_WEBAPP_REPORT),
        ReportRecord(local_id=3, vendor_id=103, tenant="B", report_type=ReportType.WAS_WEBAPP_REPORT),
        ReportRecord(local_id=4, vendor_id=104, tenant="A", report_type=ReportType.VULNERABILITY_REPORT),
    ]

    repo = InMemoryReportRepository(reports)
    client = FakeQualysClient(fail_vendor_ids={102})
    logger = ConsoleLogger()

    service = ReportCleanupService(repo, client, logger)
    service.run(CleanupParams(batch_size=2, tenant="A"))

    print("Final state:")
    for report in reports:
        print(report)
```

What this mini-project teaches:

- dataclasses
- enums
- protocols
- dependency injection
- service layer
- repository pattern
- fake external API client
- batching
- local archive regardless of vendor partial response
- testable design

---

# 26. Refactoring Checklist

Use this checklist when improving existing OOP code.

## Class responsibility

Ask:

- Can I describe this class in one sentence?
- Does it have one reason to change?
- Is it doing database, API, email, logging, parsing, and business rules together?

If yes, split it.

## Constructor quality

Bad constructor signs:

- performs API calls
- performs database queries
- opens files
- starts threads
- has too many optional flags
- requires unrelated dependencies

Good constructor:

- accepts dependencies
- validates simple fields
- keeps object ready for use

## Method quality

Good method:

- has clear name
- does one thing
- has limited side effects
- returns meaningful result or clearly mutates state

Bad method:

- 100+ lines
- many nested ifs
- uses global state
- secretly reads environment variables
- mixes validation, persistence, API calls, rendering

## Dependency rules

Prefer:

```python
service = Service(repo=repo, client=client, logger=logger)
```

Avoid:

```python
class Service:
    def run(self):
        repo = RealRepo()
        client = RealClient()
```

Direct construction inside methods makes testing harder.

---

# 27. Anti-Patterns

## God class

One class controls everything.

Fix: split by responsibility.

## Anemic domain model

Objects only hold data, while all rules live elsewhere.

Sometimes okay for DTOs, but core domain objects should protect their own invariants.

## Inheritance for code reuse only

Bad:

```python
class EmailService(DatabaseConnection):
    pass
```

An email service is not a database connection. It uses one.

## Boolean flag explosion

Bad:

```python
def process_report(report, archive=False, notify=False, dry_run=False, force=False):
    pass
```

Better:

- create separate command objects
- create strategy classes
- split workflows

## Hidden mutable class state

Bad:

```python
class Service:
    cache = {}
```

Unless intentionally shared, keep mutable state on instances.

## Overusing static methods

If a class has only static methods, it may be a module pretending to be a class.

## Deep inheritance chain

If you need five parent classes to understand behavior, refactor toward composition.

---

# 28. Practice Challenges

## Challenge 1: API Client with Retry

Build:

- `ApiClient` protocol
- `FakeApiClient`
- `RetryingApiClient` wrapper
- retry only on `TemporaryAPIError`
- test with a fake client that fails twice then succeeds

## Challenge 2: Tenant Feature Flags

Build:

- `Tenant` entity
- `FeatureFlag` enum
- `FeaturePolicy` strategy
- free/pro/enterprise policies
- `TenantService.can_use_feature()`

## Challenge 3: Report Export System

Build:

- `Exporter` protocol
- `CSVExporter`
- `JSONExporter`
- registry decorator
- `create_exporter(name)` factory
- CLI input simulation

## Challenge 4: Descriptor-Based Validation

Build descriptors:

- `RequiredString`
- `PositiveInteger`
- `EmailField`

Use them in:

- `User`
- `Tenant`
- `Listing`

## Challenge 5: Unit of Work

Build:

- `UnitOfWork` context manager
- fake repository
- rollback on exception
- commit on success

## Challenge 6: Mini ORM

Build:

- `Field` descriptor
- `Model.fields()`
- `Model.to_dict()`
- `Model.validate()`

## Challenge 7: Notification System

Build:

- `Notification` value object
- `Notifier` protocol
- `EmailNotifier`
- `SMSNotifier`
- `SlackNotifier`
- `NotificationService`
- fallback notifier wrapper

---

# 29. Interview-Level Questions

Use these questions to verify mastery.

1. What happens internally when you call `obj.method()`?
2. What is the difference between instance attribute and class attribute?
3. Why are mutable class attributes dangerous?
4. When should you use `@classmethod` instead of `@staticmethod`?
5. What problem does `@property` solve?
6. What is the difference between `__new__` and `__init__`?
7. When should you use dataclasses?
8. What is a frozen dataclass good for?
9. What is the difference between entity and value object?
10. When is inheritance better than composition?
11. What is duck typing?
12. What is a Protocol?
13. What is an abstract base class?
14. How does `super()` work in multiple inheritance?
15. What is MRO?
16. What are descriptors?
17. Why are functions descriptors in Python classes?
18. What is the difference between data descriptor and non-data descriptor?
19. What does `__slots__` do?
20. Why should hashable objects be immutable?
21. How do `__eq__` and `__hash__` interact?
22. What does `__enter__` return in a context manager?
23. When should custom exceptions be used?
24. What is dependency injection?
25. How does OOP make testing easier?
26. What is the Strategy pattern?
27. What is the Factory pattern?
28. What is the Adapter pattern?
29. What is the Command pattern?
30. What are signs of a god class?

---

# 30. Reference Cheat Sheets

## Method types

```python
class Example:
    def instance_method(self):
        pass

    @classmethod
    def class_method(cls):
        pass

    @staticmethod
    def static_method():
        pass
```

## Common dunder methods

| Method | Purpose |
|---|---|
| `__init__` | initialize object |
| `__new__` | create object |
| `__repr__` | debug representation |
| `__str__` | user-facing string |
| `__eq__` | equality |
| `__hash__` | hash support |
| `__lt__` | ordering |
| `__len__` | `len(obj)` |
| `__iter__` | iteration |
| `__next__` | iterator next item |
| `__getitem__` | indexing |
| `__setitem__` | item assignment |
| `__contains__` | `in` operator |
| `__call__` | callable object |
| `__enter__` | context manager setup |
| `__exit__` | context manager cleanup |
| `__get__` | descriptor get |
| `__set__` | descriptor set |
| `__set_name__` | descriptor class creation hook |
| `__init_subclass__` | subclass creation hook |

## Class design decision table

| Situation | Recommended design |
|---|---|
| simple stateless helper | function |
| data + small behavior | dataclass |
| data with strict validation | class or frozen dataclass |
| multiple algorithms | Strategy |
| multiple object creation paths | Factory / class methods |
| external API mismatch | Adapter |
| action needs queue/log/retry | Command object |
| shared workflow with customizable step | Template Method |
| framework-level field access | Descriptor |
| class registration | class decorator or `__init_subclass__` |
| class creation enforcement | metaclass, only if needed |

## Good class template

```python
from dataclasses import dataclass


@dataclass
class GoodClass:
    required_value: int
    name: str

    def __post_init__(self) -> None:
        self._validate()

    def _validate(self) -> None:
        if self.required_value <= 0:
            raise ValueError("required_value must be positive")

    def do_business_action(self) -> str:
        return f"Processed {self.name}"
```

## Service template

```python
from typing import Protocol


class Dependency(Protocol):
    def action(self) -> str:
        ...


class Service:
    def __init__(self, dependency: Dependency):
        self.dependency = dependency

    def execute(self) -> str:
        return self.dependency.action()
```

---

# Advanced Appendix A: Attribute Access Internals

Python attribute access is one of the most important parts of advanced OOP.

## `__getattribute__` vs `__getattr__`

`__getattribute__` runs for every attribute access. `__getattr__` runs only when normal lookup fails.

```python
class Settings:
    def __init__(self):
        self.debug = True

    def __getattr__(self, name: str):
        if name.startswith("FEATURE_"):
            return False
        raise AttributeError(name)


settings = Settings()
print(settings.debug)
print(settings.FEATURE_NEW_DASHBOARD)

try:
    print(settings.unknown)
except AttributeError as exc:
    print("Missing:", exc)
```

Use `__getattribute__` rarely because it is easy to create infinite recursion.

```python
class AuditAccess:
    def __init__(self):
        self.name = "secure object"

    def __getattribute__(self, name):
        print(f"Accessing {name}")
        return super().__getattribute__(name)


obj = AuditAccess()
print(obj.name)
```

---

# Advanced Appendix B: Building a Descriptor Validation Library

Copy into `validation_demo.py`:

```python
class ValidationError(Exception):
    pass


class Validator:
    def __set_name__(self, owner, name):
        self.name = name
        self.private_name = f"_{name}"

    def __get__(self, instance, owner):
        if instance is None:
            return self
        return getattr(instance, self.private_name)

    def __set__(self, instance, value):
        self.validate(value)
        setattr(instance, self.private_name, value)

    def validate(self, value):
        raise NotImplementedError


class RequiredString(Validator):
    def validate(self, value):
        if not isinstance(value, str):
            raise ValidationError(f"{self.name} must be a string")
        if not value.strip():
            raise ValidationError(f"{self.name} cannot be empty")


class PositiveInt(Validator):
    def validate(self, value):
        if not isinstance(value, int):
            raise ValidationError(f"{self.name} must be int")
        if value <= 0:
            raise ValidationError(f"{self.name} must be positive")


class Email(Validator):
    def validate(self, value):
        if not isinstance(value, str) or "@" not in value:
            raise ValidationError(f"{self.name} must be a valid email")


class TenantSignup:
    name = RequiredString()
    owner_email = Email()
    max_users = PositiveInt()

    def __init__(self, name: str, owner_email: str, max_users: int):
        self.name = name
        self.owner_email = owner_email
        self.max_users = max_users

    def __repr__(self):
        return f"TenantSignup(name={self.name!r}, owner_email={self.owner_email!r}, max_users={self.max_users!r})"


signup = TenantSignup("Prime Dealers", "owner@example.com", 10)
print(signup)

try:
    TenantSignup("", "bad-email", -1)
except ValidationError as exc:
    print("Validation failed:", exc)
```

This is how you should think about descriptors: reusable attribute behavior.

---

# Advanced Appendix C: Clean Plugin Architecture

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Protocol


class Plugin(Protocol):
    name: str

    def execute(self, payload: dict) -> dict:
        ...


class PluginRegistry:
    def __init__(self):
        self._plugins: dict[str, type[Plugin]] = {}

    def register(self, plugin_cls: type[Plugin]) -> type[Plugin]:
        self._plugins[plugin_cls.name] = plugin_cls
        return plugin_cls

    def create(self, name: str) -> Plugin:
        try:
            return self._plugins[name]()
        except KeyError:
            raise ValueError(f"Unknown plugin: {name}")

    def names(self) -> list[str]:
        return sorted(self._plugins)


registry = PluginRegistry()


@registry.register
class NormalizePhonePlugin:
    name = "normalize_phone"

    def execute(self, payload: dict) -> dict:
        phone = payload["phone"].replace(" ", "").replace("-", "")
        return {**payload, "phone": phone}


@registry.register
class LowerEmailPlugin:
    name = "lower_email"

    def execute(self, payload: dict) -> dict:
        return {**payload, "email": payload["email"].lower()}


@dataclass
class Pipeline:
    plugins: list[Plugin]

    def run(self, payload: dict) -> dict:
        for plugin in self.plugins:
            payload = plugin.execute(payload)
        return payload


pipeline = Pipeline([
    registry.create("normalize_phone"),
    registry.create("lower_email"),
])

print(registry.names())
print(pipeline.run({"phone": "+92 300-123", "email": "USER@EXAMPLE.COM"}))
```

---

# Advanced Appendix D: OOP Logging Without Coupling

```python
from typing import Protocol


class Logger(Protocol):
    def info(self, message: str) -> None: ...
    def error(self, message: str) -> None: ...


class ConsoleLogger:
    def info(self, message: str) -> None:
        print("INFO:", message)

    def error(self, message: str) -> None:
        print("ERROR:", message)


class ListLogger:
    def __init__(self):
        self.messages: list[str] = []

    def info(self, message: str) -> None:
        self.messages.append(f"INFO: {message}")

    def error(self, message: str) -> None:
        self.messages.append(f"ERROR: {message}")


class ImportService:
    def __init__(self, logger: Logger):
        self.logger = logger

    def import_rows(self, rows: list[dict]) -> int:
        self.logger.info(f"Importing {len(rows)} rows")
        return len(rows)


logger = ListLogger()
service = ImportService(logger)
service.import_rows([{"id": 1}])
print(logger.messages)
```

This keeps production logging and test logging separate.

---

# Advanced Appendix E: Practical OOP Folder Structure

For a Django/DRF or FastAPI backend, use a structure like this:

```text
app/
  reports/
    domain/
      entities.py
      value_objects.py
      events.py
      exceptions.py
    application/
      commands.py
      services.py
      handlers.py
      ports.py
    infrastructure/
      django_repositories.py
      qualys_client.py
      email_sender.py
    presentation/
      serializers.py
      views.py
    tests/
      test_domain.py
      test_services.py
      test_repositories.py
```

Rules:

- `domain` knows nothing about Django, HTTP, database, Celery, or external APIs.
- `application` coordinates workflows.
- `infrastructure` implements database/API/email details.
- `presentation` handles request/response.
- Tests can replace infrastructure with fakes.

---

# Final Mastery Roadmap

## Phase 1: Core mechanics

Master:

- class vs instance attributes
- method binding
- `self`
- properties
- dataclasses
- special methods

## Phase 2: Design mechanics

Master:

- composition
- inheritance
- protocols
- ABCs
- dependency injection
- exceptions

## Phase 3: Python internals

Master:

- descriptors
- MRO
- `super()`
- `__slots__`
- `__getattr__`
- `__getattribute__`
- class decorators
- `__init_subclass__`

## Phase 4: Architecture

Master:

- repositories
- services
- factories
- strategies
- commands
- events
- unit of work
- plugin architecture

## Phase 5: Production discipline

Master:

- testing with fakes/mocks
- logging through protocols
- stable public APIs
- refactoring safely
- avoiding god classes
- keeping domain pure

---

# Official References for Deeper Reading

These are the official Python documentation areas worth reading after practicing this guide:

- Python Classes Tutorial: https://docs.python.org/3/tutorial/classes.html
- Python Data Model / Special Methods: https://docs.python.org/3/reference/datamodel.html
- Descriptor HOWTO: https://docs.python.org/3/howto/descriptor.html
- MRO HOWTO: https://docs.python.org/3/howto/mro.html
- `abc` module: https://docs.python.org/3/library/abc.html
- `typing` module: https://docs.python.org/3/library/typing.html
- `dataclasses` module: https://docs.python.org/3/library/dataclasses.html
- Enum HOWTO: https://docs.python.org/3/howto/enum.html

---

# Last Advice

Master-level OOP is not about writing more classes. It is about creating objects that make the system easier to change.

A strong Python OOP developer can answer:

- Which rule belongs inside the object?
- Which dependency should be injected?
- Which interface should be stable?
- Which object should be replaceable in tests?
- Which inheritance chain is helping, and which is hiding complexity?
- Which part should be a function instead of a class?

Keep practicing by converting real procedural scripts into small, focused objects with clear responsibilities.
