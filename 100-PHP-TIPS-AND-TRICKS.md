# 100 PHP Tips & Tricks for Professional Developers

A comprehensive guide to writing professional, clean, and efficient PHP code. Each tip shows the **wrong approach** ❌ followed by the **correct approach** ✅.

---

## Table of Contents

1. [Type Declarations & Strict Types](#type-declarations--strict-types)
2. [Null Safety & Null Coalescing](#null-safety--null-coalescing)
3. [Array Operations](#array-operations)
4. [String Handling](#string-handling)
5. [Functions & Methods](#functions--methods)
6. [Object-Oriented Programming](#object-oriented-programming)
7. [Error Handling](#error-handling)
8. [Database & PDO](#database--pdo)
9. [Security](#security)
10. [Performance Optimization](#performance-optimization)
11. [Modern PHP Features](#modern-php-features)
12. [Laravel Best Practices](#laravel-best-practices)

---

## Type Declarations & Strict Types

### 1. Always Use Strict Types

**❌ Wrong:**

```php
<?php
function add($a, $b) {
    return $a + $b;
}
```

**✅ Correct:**

```php
<?php
declare(strict_types=1);

function add(int $a, int $b): int {
    return $a + $b;
}
```

---

### 2. Use Return Type Declarations

**❌ Wrong:**

```php
function getUserName($userId) {
    return User::find($userId)->name;
}
```

**✅ Correct:**

```php
function getUserName(int $userId): ?string {
    return User::find($userId)?->name;
}
```

---

### 3. Use Property Type Declarations (PHP 7.4+)

**❌ Wrong:**

```php
class User {
    private $name;
    private $email;
}
```

**✅ Correct:**

```php
class User {
    private string $name;
    private string $email;
    private ?int $age = null;
}
```

---

## Null Safety & Null Coalescing

### 4. Use Null Coalescing Operator

**❌ Wrong:**

```php
$username = isset($_GET['user']) ? $_GET['user'] : 'guest';
```

**✅ Correct:**

```php
$username = $_GET['user'] ?? 'guest';
```

---

### 5. Use Null Coalescing Assignment Operator (PHP 7.4+)

**❌ Wrong:**

```php
if (!isset($config['timeout'])) {
    $config['timeout'] = 30;
}
```

**✅ Correct:**

```php
$config['timeout'] ??= 30;
```

---

### 6. Use Nullsafe Operator (PHP 8.0+)

**❌ Wrong:**

```php
$country = null;
if ($user !== null && $user->getAddress() !== null) {
    $country = $user->getAddress()->getCountry();
}
```

**✅ Correct:**

```php
$country = $user?->getAddress()?->getCountry();
```

---

## Array Operations

### 7. Use Short Array Syntax

**❌ Wrong:**

```php
$fruits = array('apple', 'banana', 'orange');
```

**✅ Correct:**

```php
$fruits = ['apple', 'banana', 'orange'];
```

---

### 8. Use array_key_exists() for Checking Keys

**❌ Wrong:**

```php
if (isset($array[$key])) {
    // This fails if value is null
}
```

**✅ Correct:**

```php
if (array_key_exists($key, $array)) {
    // This works even if value is null
}
```

---

### 9. Use Spread Operator for Array Merging

**❌ Wrong:**

```php
$result = array_merge($array1, $array2, $array3);
```

**✅ Correct:**

```php
$result = [...$array1, ...$array2, ...$array3];
```

---

### 10. Use array_filter() with Callback

**❌ Wrong:**

```php
$result = [];
foreach ($numbers as $number) {
    if ($number > 10) {
        $result[] = $number;
    }
}
```

**✅ Correct:**

```php
$result = array_filter($numbers, fn($n) => $n > 10);
```

---

### 11. Use array_map() for Transformations

**❌ Wrong:**

```php
$result = [];
foreach ($users as $user) {
    $result[] = $user->name;
}
```

**✅ Correct:**

```php
$result = array_map(fn($user) => $user->name, $users);
```

---

### 12. Use array_column() for Extracting Values

**❌ Wrong:**

```php
$names = [];
foreach ($users as $user) {
    $names[] = $user['name'];
}
```

**✅ Correct:**

```php
$names = array_column($users, 'name');
```

---

### 13. Use in_array() with Strict Comparison

**❌ Wrong:**

```php
if (in_array($needle, $haystack)) {
    // '0' == 'string' returns true!
}
```

**✅ Correct:**

```php
if (in_array($needle, $haystack, true)) {
    // Strict comparison
}
```

---

### 14. Use Unpacking for Function Arguments

**❌ Wrong:**

```php
$date = new DateTime();
$date->setDate($dateArray[0], $dateArray[1], $dateArray[2]);
```

**✅ Correct:**

```php
$date = new DateTime();
$date->setDate(...$dateArray);
```

---

## String Handling

### 15. Use Heredoc/Nowdoc for Multi-line Strings

**❌ Wrong:**

```php
$html = "<div>\n";
$html .= "    <p>Hello</p>\n";
$html .= "</div>";
```

**✅ Correct:**

```php
$html = <<<HTML
<div>
    <p>Hello</p>
</div>
HTML;
```

---

### 16. Use str_contains() Instead of strpos() (PHP 8.0+)

**❌ Wrong:**

```php
if (strpos($haystack, $needle) !== false) {
    // Found
}
```

**✅ Correct:**

```php
if (str_contains($haystack, $needle)) {
    // Found
}
```

---

### 17. Use str_starts_with() and str_ends_with() (PHP 8.0+)

**❌ Wrong:**

```php
if (substr($string, 0, strlen($prefix)) === $prefix) {
    // Starts with
}
```

**✅ Correct:**

```php
if (str_starts_with($string, $prefix)) {
    // Starts with
}
```

---

### 18. Use sprintf() for String Formatting

**❌ Wrong:**

```php
$message = "User " . $name . " has " . $points . " points";
```

**✅ Correct:**

```php
$message = sprintf("User %s has %d points", $name, $points);
```

---

### 19. Use trim() Family Functions Properly

**❌ Wrong:**

```php
$clean = str_replace(' ', '', $string);
```

**✅ Correct:**

```php
$clean = trim($string);        // Remove whitespace from both ends
$clean = ltrim($string);       // Remove from left
$clean = rtrim($string);       // Remove from right
$clean = trim($string, '.,');  // Remove specific characters
```

---

## Functions & Methods

### 20. Use Arrow Functions for Simple Callbacks (PHP 7.4+)

**❌ Wrong:**

```php
$result = array_map(function($n) {
    return $n * 2;
}, $numbers);
```

**✅ Correct:**

```php
$result = array_map(fn($n) => $n * 2, $numbers);
```

---

### 21. Use Named Arguments (PHP 8.0+)

**❌ Wrong:**

```php
setcookie('name', 'value', 0, '', '', false, true);
```

**✅ Correct:**

```php
setcookie(
    name: 'name',
    value: 'value',
    httponly: true
);
```

---

### 22. Use Variadic Functions Instead of func_get_args()

**❌ Wrong:**

```php
function sum() {
    $args = func_get_args();
    return array_sum($args);
}
```

**✅ Correct:**

```php
function sum(int ...$numbers): int {
    return array_sum($numbers);
}
```

---

### 23. Use Type Hinting for Arrays

**❌ Wrong:**

```php
function processUsers($users) {
    foreach ($users as $user) {
        // ...
    }
}
```

**✅ Correct:**

```php
function processUsers(array $users): void {
    foreach ($users as $user) {
        // ...
    }
}
```

---

### 24. Use Early Returns

**❌ Wrong:**

```php
function process($data) {
    if ($data !== null) {
        if (count($data) > 0) {
            if ($data['status'] === 'active') {
                return true;
            } else {
                return false;
            }
        } else {
            return false;
        }
    } else {
        return false;
    }
}
```

**✅ Correct:**

```php
function process(?array $data): bool {
    if ($data === null) {
        return false;
    }

    if (count($data) === 0) {
        return false;
    }

    return $data['status'] === 'active';
}
```

---

## Object-Oriented Programming

### 25. Use Constructor Property Promotion (PHP 8.0+)

**❌ Wrong:**

```php
class User {
    private string $name;
    private string $email;

    public function __construct(string $name, string $email) {
        $this->name = $name;
        $this->email = $email;
    }
}
```

**✅ Correct:**

```php
class User {
    public function __construct(
        private string $name,
        private string $email
    ) {}
}
```

---

### 26. Use Readonly Properties (PHP 8.1+)

**❌ Wrong:**

```php
class User {
    private string $id;

    public function __construct(string $id) {
        $this->id = $id;
    }

    public function getId(): string {
        return $this->id;
    }
}
```

**✅ Correct:**

```php
class User {
    public function __construct(
        public readonly string $id
    ) {}
}
```

---

### 27. Use Enums Instead of Constants (PHP 8.1+)

**❌ Wrong:**

```php
class Status {
    public const PENDING = 'pending';
    public const APPROVED = 'approved';
    public const REJECTED = 'rejected';
}
```

**✅ Correct:**

```php
enum Status: string {
    case PENDING = 'pending';
    case APPROVED = 'approved';
    case REJECTED = 'rejected';
}
```

---

### 28. Use Interfaces for Contracts

**❌ Wrong:**

```php
class UserRepository {
    public function find($id) {
        // ...
    }
}
```

**✅ Correct:**

```php
interface UserRepositoryInterface {
    public function find(int $id): ?User;
}

class UserRepository implements UserRepositoryInterface {
    public function find(int $id): ?User {
        // ...
    }
}
```

---

### 29. Use Abstract Classes for Shared Behavior

**❌ Wrong:**

```php
class EmailNotification {
    public function send() {
        $this->prepare();
        $this->sendEmail();
        $this->log();
    }
}

class SmsNotification {
    public function send() {
        $this->prepare();
        $this->sendSms();
        $this->log();
    }
}
```

**✅ Correct:**

```php
abstract class Notification {
    public function send(): void {
        $this->prepare();
        $this->deliver();
        $this->log();
    }

    abstract protected function deliver(): void;

    protected function prepare(): void {
        // Common preparation logic
    }

    protected function log(): void {
        // Common logging logic
    }
}

class EmailNotification extends Notification {
    protected function deliver(): void {
        // Email-specific delivery
    }
}
```

---

### 30. Use Traits for Reusable Behavior

**❌ Wrong:**

```php
class User {
    public function createdAt() { /* ... */ }
    public function updatedAt() { /* ... */ }
}

class Post {
    public function createdAt() { /* ... */ }
    public function updatedAt() { /* ... */ }
}
```

**✅ Correct:**

```php
trait Timestamps {
    public function createdAt(): ?DateTime {
        return $this->created_at;
    }

    public function updatedAt(): ?DateTime {
        return $this->updated_at;
    }
}

class User {
    use Timestamps;
}

class Post {
    use Timestamps;
}
```

---

### 31. Use Final Classes When Inheritance Isn't Needed

**❌ Wrong:**

```php
class ValueObject {
    // This shouldn't be extended
}
```

**✅ Correct:**

```php
final class ValueObject {
    // Prevents inheritance
}
```

---

### 32. Use Static Analysis Tools

**❌ Wrong:**

```php
// No docblocks or type hints
function process($data) {
    return $data->value;
}
```

**✅ Correct:**

```php
/**
 * @param object{value: string} $data
 * @return string
 */
function process(object $data): string {
    return $data->value;
}
```

---

## Error Handling

### 33. Use Try-Catch Blocks Properly

**❌ Wrong:**

```php
try {
    $user = User::find($id);
    $user->update($data);
    $user->sendEmail();
    $user->log();
} catch (Exception $e) {
    // Catches everything, hard to debug
}
```

**✅ Correct:**

```php
try {
    $user = User::findOrFail($id);
    $user->update($data);
    $user->sendEmail();
} catch (ModelNotFoundException $e) {
    Log::error("User not found: {$id}");
    throw new UserNotFoundException();
} catch (ValidationException $e) {
    Log::warning("Validation failed", $e->errors());
    throw $e;
} catch (MailException $e) {
    Log::error("Email failed", ['user' => $id]);
    // Don't throw, email failure shouldn't stop the process
}
```

---

### 34. Create Custom Exceptions

**❌ Wrong:**

```php
throw new Exception('User not found');
throw new Exception('Invalid payment');
throw new Exception('Database error');
```

**✅ Correct:**

```php
class UserNotFoundException extends Exception {}
class InvalidPaymentException extends Exception {}
class DatabaseException extends Exception {}

throw new UserNotFoundException("User {$id} not found");
```

---

### 35. Use Finally Block for Cleanup

**❌ Wrong:**

```php
$file = fopen('file.txt', 'r');
try {
    // Process file
    fclose($file);
} catch (Exception $e) {
    fclose($file);
    throw $e;
}
```

**✅ Correct:**

```php
$file = fopen('file.txt', 'r');
try {
    // Process file
} catch (Exception $e) {
    Log::error('File processing failed', ['error' => $e->getMessage()]);
    throw $e;
} finally {
    fclose($file);
}
```

---

### 36. Don't Suppress Errors with @

**❌ Wrong:**

```php
$result = @file_get_contents($url);
```

**✅ Correct:**

```php
try {
    $result = file_get_contents($url);
    if ($result === false) {
        throw new RuntimeException("Failed to fetch URL: {$url}");
    }
} catch (Exception $e) {
    Log::error('URL fetch failed', ['url' => $url, 'error' => $e->getMessage()]);
    throw $e;
}
```

---

## Database & PDO

### 37. Use Prepared Statements

**❌ Wrong:**

```php
$sql = "SELECT * FROM users WHERE email = '$email'";
$result = mysqli_query($conn, $sql);
```

**✅ Correct:**

```php
$stmt = $pdo->prepare('SELECT * FROM users WHERE email = :email');
$stmt->execute(['email' => $email]);
$result = $stmt->fetchAll();
```

---

### 38. Use Query Builder Instead of Raw SQL

**❌ Wrong:**

```php
$users = DB::select("SELECT * FROM users WHERE status = 'active' AND age > 18");
```

**✅ Correct:**

```php
$users = DB::table('users')
    ->where('status', 'active')
    ->where('age', '>', 18)
    ->get();
```

---

### 39. Use Eloquent Relationships

**❌ Wrong:**

```php
$user = User::find($id);
$posts = Post::where('user_id', $user->id)->get();
foreach ($posts as $post) {
    $comments = Comment::where('post_id', $post->id)->get();
}
```

**✅ Correct:**

```php
$user = User::with('posts.comments')->find($id);
```

---

### 40. Use Chunking for Large Datasets

**❌ Wrong:**

```php
$users = User::all(); // Loads everything into memory!
foreach ($users as $user) {
    // Process
}
```

**✅ Correct:**

```php
User::chunk(100, function ($users) {
    foreach ($users as $user) {
        // Process
    }
});

// Or use lazy collections
User::lazy()->each(function ($user) {
    // Process
});
```

---

### 41. Use Database Transactions

**❌ Wrong:**

```php
$user->update(['balance' => $user->balance - 100]);
$seller->update(['balance' => $seller->balance + 100]);
// What if second update fails?
```

**✅ Correct:**

```php
DB::transaction(function () use ($user, $seller) {
    $user->update(['balance' => $user->balance - 100]);
    $seller->update(['balance' => $seller->balance + 100]);
});
```

---

### 42. Use Scopes for Reusable Queries

**❌ Wrong:**

```php
$activeUsers = User::where('status', 'active')->get();
$activeAdmins = User::where('status', 'active')
    ->where('role', 'admin')
    ->get();
```

**✅ Correct:**

```php
// In User model
public function scopeActive($query) {
    return $query->where('status', 'active');
}

public function scopeAdmins($query) {
    return $query->where('role', 'admin');
}

// Usage
$activeUsers = User::active()->get();
$activeAdmins = User::active()->admins()->get();
```

---

## Security

### 43. Use Password Hashing

**❌ Wrong:**

```php
$password = md5($userPassword);
// or
$password = sha1($userPassword);
```

**✅ Correct:**

```php
$password = password_hash($userPassword, PASSWORD_ARGON2ID);

// Verification
if (password_verify($userPassword, $hashedPassword)) {
    // Password is correct
}
```

---

### 44. Use CSRF Protection

**❌ Wrong:**

```php
<form method="POST" action="/update">
    <input type="text" name="email">
    <button>Submit</button>
</form>
```

**✅ Correct:**

```php
<form method="POST" action="/update">
    @csrf
    <input type="text" name="email">
    <button>Submit</button>
</form>
```

---

### 45. Validate and Sanitize Input

**❌ Wrong:**

```php
$email = $_POST['email'];
User::where('email', $email)->first();
```

**✅ Correct:**

```php
$email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
if ($email === false) {
    throw new ValidationException('Invalid email');
}

// Or in Laravel
$validated = $request->validate([
    'email' => 'required|email|max:255',
]);
```

---

### 46. Use Parameterized Queries

**❌ Wrong:**

```php
$query = "DELETE FROM users WHERE id = " . $_GET['id'];
```

**✅ Correct:**

```php
$stmt = $pdo->prepare('DELETE FROM users WHERE id = :id');
$stmt->execute(['id' => $_GET['id']]);
```

---

### 47. Escape Output

**❌ Wrong:**

```php
echo $user->name; // XSS vulnerability!
```

**✅ Correct:**

```php
echo htmlspecialchars($user->name, ENT_QUOTES, 'UTF-8');

// In Blade
{{ $user->name }} // Auto-escaped
{!! $user->name !!} // Not escaped (use carefully)
```

---

### 48. Use Environment Variables for Secrets

**❌ Wrong:**

```php
$apiKey = 'sk-1234567890abcdef';
$dbPassword = 'MySecretPass123';
```

**✅ Correct:**

```php
$apiKey = env('API_KEY');
$dbPassword = env('DB_PASSWORD');

// In .env file
API_KEY=sk-1234567890abcdef
DB_PASSWORD=MySecretPass123
```

---

### 49. Implement Rate Limiting

**❌ Wrong:**

```php
// No rate limiting
public function login(Request $request) {
    // Login logic
}
```

**✅ Correct:**

```php
// In Laravel
Route::middleware('throttle:5,1')->group(function () {
    Route::post('/login', [AuthController::class, 'login']);
});
```

---

### 50. Use Secure Session Configuration

**❌ Wrong:**

```php
session_start();
```

**✅ Correct:**

```php
ini_set('session.cookie_httponly', 1);
ini_set('session.cookie_secure', 1);
ini_set('session.cookie_samesite', 'Strict');
session_start();
```

---

## Performance Optimization

### 51. Use Caching

**❌ Wrong:**

```php
public function getPopularPosts() {
    return Post::where('views', '>', 1000)
        ->orderBy('views', 'desc')
        ->get();
}
```

**✅ Correct:**

```php
public function getPopularPosts() {
    return Cache::remember('popular_posts', 3600, function () {
        return Post::where('views', '>', 1000)
            ->orderBy('views', 'desc')
            ->get();
    });
}
```

---

### 52. Use Eager Loading to Avoid N+1 Queries

**❌ Wrong:**

```php
$posts = Post::all();
foreach ($posts as $post) {
    echo $post->user->name; // N+1 query problem!
}
```

**✅ Correct:**

```php
$posts = Post::with('user')->get();
foreach ($posts as $post) {
    echo $post->user->name; // Single query
}
```

---

### 53. Use Lazy Collections for Memory Efficiency

**❌ Wrong:**

```php
$users = User::all(); // Loads 1 million users into memory
$users->map(function ($user) {
    return $user->email;
});
```

**✅ Correct:**

```php
User::lazy()->map(function ($user) {
    return $user->email;
});
```

---

### 54. Use Database Indexing

**❌ Wrong:**

```php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('email');
    $table->string('username');
});
```

**✅ Correct:**

```php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('email')->unique();
    $table->string('username')->index();

    $table->index(['status', 'created_at']);
});
```

---

### 55. Use Select to Limit Columns

**❌ Wrong:**

```php
$users = User::all(); // Selects all columns
```

**✅ Correct:**

```php
$users = User::select('id', 'name', 'email')->get();
```

---

### 56. Use Generators for Large Data Sets

**❌ Wrong:**

```php
function getNumbers() {
    $numbers = [];
    for ($i = 0; $i < 1000000; $i++) {
        $numbers[] = $i;
    }
    return $numbers;
}
```

**✅ Correct:**

```php
function getNumbers() {
    for ($i = 0; $i < 1000000; $i++) {
        yield $i;
    }
}
```

---

### 57. Use OpCache

**❌ Wrong:**

```php
// Not configuring OpCache in php.ini
```

**✅ Correct:**

```ini
; In php.ini
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=10000
opcache.validate_timestamps=0 ; In production
```

---

### 58. Avoid Using Count in Loops

**❌ Wrong:**

```php
for ($i = 0; $i < count($array); $i++) {
    // count() is called on every iteration!
}
```

**✅ Correct:**

```php
$length = count($array);
for ($i = 0; $i < $length; $i++) {
    // count() called once
}

// Or better
foreach ($array as $item) {
    // Do something
}
```

---

## Modern PHP Features

### 59. Use Match Expression (PHP 8.0+)

**❌ Wrong:**

```php
switch ($status) {
    case 'pending':
        $message = 'Waiting for approval';
        break;
    case 'approved':
        $message = 'Approved successfully';
        break;
    case 'rejected':
        $message = 'Request rejected';
        break;
    default:
        $message = 'Unknown status';
}
```

**✅ Correct:**

```php
$message = match($status) {
    'pending' => 'Waiting for approval',
    'approved' => 'Approved successfully',
    'rejected' => 'Request rejected',
    default => 'Unknown status',
};
```

---

### 60. Use Union Types (PHP 8.0+)

**❌ Wrong:**

```php
/**
 * @param int|string $id
 */
function find($id) {
    // ...
}
```

**✅ Correct:**

```php
function find(int|string $id): User|null {
    // ...
}
```

---

### 61. Use Mixed Type (PHP 8.0+)

**❌ Wrong:**

```php
/**
 * @param mixed $value
 * @return mixed
 */
function process($value) {
    return $value;
}
```

**✅ Correct:**

```php
function process(mixed $value): mixed {
    return $value;
}
```

---

### 62. Use Attributes Instead of Annotations (PHP 8.0+)

**❌ Wrong:**

```php
/**
 * @Route("/api/users", methods={"GET"})
 */
public function index() {
    // ...
}
```

**✅ Correct:**

```php
#[Route("/api/users", methods: ["GET"])]
public function index() {
    // ...
}
```

---

### 63. Use First-Class Callable Syntax (PHP 8.1+)

**❌ Wrong:**

```php
$result = array_map('strtoupper', $strings);

$result = array_map(function($item) {
    return $this->process($item);
}, $items);
```

**✅ Correct:**

```php
$result = array_map(strtoupper(...), $strings);

$result = array_map($this->process(...), $items);
```

---

### 64. Use New in Initializers (PHP 8.1+)

**❌ Wrong:**

```php
class Service {
    private Logger $logger;

    public function __construct() {
        $this->logger = new Logger();
    }
}
```

**✅ Correct:**

```php
class Service {
    public function __construct(
        private Logger $logger = new Logger()
    ) {}
}
```

---

## Laravel Best Practices

### 65. Use Route Model Binding

**❌ Wrong:**

```php
Route::get('/users/{id}', function ($id) {
    $user = User::findOrFail($id);
    return view('users.show', compact('user'));
});
```

**✅ Correct:**

```php
Route::get('/users/{user}', function (User $user) {
    return view('users.show', compact('user'));
});
```

---

### 66. Use Form Requests for Validation

**❌ Wrong:**

```php
public function store(Request $request) {
    $request->validate([
        'name' => 'required|max:255',
        'email' => 'required|email|unique:users',
        'password' => 'required|min:8',
    ]);
}
```

**✅ Correct:**

```php
public function store(StoreUserRequest $request) {
    // Validation already done
    $validated = $request->validated();
}

// StoreUserRequest
class StoreUserRequest extends FormRequest {
    public function rules(): array {
        return [
            'name' => 'required|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8',
        ];
    }
}
```

---

### 67. Use Resource Controllers

**❌ Wrong:**

```php
Route::get('/users', [UserController::class, 'index']);
Route::get('/users/create', [UserController::class, 'create']);
Route::post('/users', [UserController::class, 'store']);
Route::get('/users/{id}', [UserController::class, 'show']);
// ... more routes
```

**✅ Correct:**

```php
Route::resource('users', UserController::class);
```

---

### 68. Use API Resources for Transforming Data

**❌ Wrong:**

```php
public function index() {
    return User::all();
}
```

**✅ Correct:**

```php
public function index() {
    return UserResource::collection(User::all());
}

// UserResource
class UserResource extends JsonResource {
    public function toArray($request): array {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'created_at' => $this->created_at->toDateTimeString(),
        ];
    }
}
```

---

### 69. Use Events and Listeners

**❌ Wrong:**

```php
public function store(Request $request) {
    $user = User::create($request->validated());

    // Send welcome email
    Mail::to($user->email)->send(new WelcomeEmail($user));

    // Log user creation
    Log::info("User created: {$user->id}");

    // Update statistics
    Statistics::increment('users_count');
}
```

**✅ Correct:**

```php
public function store(Request $request) {
    $user = User::create($request->validated());

    event(new UserCreated($user));
}

// Event listeners handle the rest
class SendWelcomeEmail {
    public function handle(UserCreated $event) {
        Mail::to($event->user->email)
            ->send(new WelcomeEmail($event->user));
    }
}
```

---

### 70. Use Jobs for Time-Consuming Tasks

**❌ Wrong:**

```php
public function importUsers(Request $request) {
    $file = $request->file('users');
    $users = Excel::import($file);

    foreach ($users as $userData) {
        User::create($userData);
    }

    return redirect()->back();
}
```

**✅ Correct:**

```php
public function importUsers(Request $request) {
    $file = $request->file('users');

    ImportUsersJob::dispatch($file);

    return redirect()->back()
        ->with('message', 'Import started!');
}
```

---

### 71. Use Collections Effectively

**❌ Wrong:**

```php
$activeUsers = [];
foreach ($users as $user) {
    if ($user->status === 'active') {
        $activeUsers[] = $user;
    }
}

$emails = [];
foreach ($activeUsers as $user) {
    $emails[] = $user->email;
}
```

**✅ Correct:**

```php
$emails = collect($users)
    ->filter(fn($user) => $user->status === 'active')
    ->pluck('email')
    ->toArray();
```

---

### 72. Use Service Classes for Business Logic

**❌ Wrong:**

```php
public function checkout(Request $request) {
    $cart = Cart::find($request->cart_id);
    $total = 0;
    foreach ($cart->items as $item) {
        $total += $item->price * $item->quantity;
    }

    $payment = Payment::create([
        'amount' => $total,
        'user_id' => auth()->id(),
    ]);

    // Process payment
    // Send confirmation email
    // Update inventory
    // Create invoice
}
```

**✅ Correct:**

```php
public function checkout(Request $request) {
    return $this->checkoutService->process(
        $request->cart_id,
        auth()->user()
    );
}

// CheckoutService
class CheckoutService {
    public function process(int $cartId, User $user) {
        $cart = $this->cartRepository->find($cartId);
        $total = $this->calculateTotal($cart);
        $payment = $this->processPayment($total, $user);

        $this->sendConfirmation($user, $payment);
        $this->updateInventory($cart);
        $this->generateInvoice($payment);

        return $payment;
    }
}
```

---

### 73. Use Policies for Authorization

**❌ Wrong:**

```php
public function update(Request $request, Post $post) {
    if (auth()->id() !== $post->user_id && !auth()->user()->isAdmin()) {
        abort(403);
    }

    $post->update($request->validated());
}
```

**✅ Correct:**

```php
public function update(Request $request, Post $post) {
    $this->authorize('update', $post);

    $post->update($request->validated());
}

// PostPolicy
class PostPolicy {
    public function update(User $user, Post $post): bool {
        return $user->id === $post->user_id || $user->isAdmin();
    }
}
```

---

### 74. Use Accessors and Mutators

**❌ Wrong:**

```php
$user = User::find(1);
echo strtoupper($user->name);

$user->password = bcrypt($password);
```

**✅ Correct:**

```php
// In User model
protected function name(): Attribute {
    return Attribute::make(
        get: fn($value) => ucfirst($value),
    );
}

protected function password(): Attribute {
    return Attribute::make(
        set: fn($value) => bcrypt($value),
    );
}

// Usage
echo $user->name; // Automatically capitalized
$user->password = 'secret'; // Automatically hashed
```

---

### 75. Use Query Scopes

**❌ Wrong:**

```php
$popularPosts = Post::where('views', '>', 1000)
    ->where('status', 'published')
    ->orderBy('views', 'desc')
    ->get();
```

**✅ Correct:**

```php
// In Post model
public function scopePopular($query, $threshold = 1000) {
    return $query->where('views', '>', $threshold);
}

public function scopePublished($query) {
    return $query->where('status', 'published');
}

// Usage
$popularPosts = Post::popular()
    ->published()
    ->orderBy('views', 'desc')
    ->get();
```

---

## Code Organization

### 76. Use Single Responsibility Principle

**❌ Wrong:**

```php
class User {
    public function save() { /* ... */ }
    public function sendEmail() { /* ... */ }
    public function generatePdf() { /* ... */ }
    public function processPayment() { /* ... */ }
}
```

**✅ Correct:**

```php
class User {
    public function save() { /* ... */ }
}

class EmailService {
    public function send(User $user) { /* ... */ }
}

class PdfGenerator {
    public function generate(User $user) { /* ... */ }
}

class PaymentProcessor {
    public function process(User $user, $amount) { /* ... */ }
}
```

---

### 77. Use Dependency Injection

**❌ Wrong:**

```php
class UserController {
    public function index() {
        $users = (new UserRepository())->all();
        return view('users.index', compact('users'));
    }
}
```

**✅ Correct:**

```php
class UserController {
    public function __construct(
        private UserRepository $userRepository
    ) {}

    public function index() {
        $users = $this->userRepository->all();
        return view('users.index', compact('users'));
    }
}
```

---

### 78. Use Constants Instead of Magic Numbers

**❌ Wrong:**

```php
if ($user->status === 1) {
    // Active user
}

if ($payment->type === 2) {
    // Credit card payment
}
```

**✅ Correct:**

```php
class User {
    public const STATUS_ACTIVE = 1;
    public const STATUS_INACTIVE = 0;
}

class Payment {
    public const TYPE_CREDIT_CARD = 2;
    public const TYPE_PAYPAL = 1;
}

if ($user->status === User::STATUS_ACTIVE) {
    // Active user
}

if ($payment->type === Payment::TYPE_CREDIT_CARD) {
    // Credit card payment
}
```

---

### 79. Avoid Deep Nesting

**❌ Wrong:**

```php
public function process($data) {
    if (isset($data['user'])) {
        if ($data['user']['status'] === 'active') {
            if ($data['user']['balance'] > 0) {
                if ($data['user']['verified']) {
                    // Process
                }
            }
        }
    }
}
```

**✅ Correct:**

```php
public function process($data) {
    if (!isset($data['user'])) {
        return;
    }

    $user = $data['user'];

    if ($user['status'] !== 'active') {
        return;
    }

    if ($user['balance'] <= 0) {
        return;
    }

    if (!$user['verified']) {
        return;
    }

    // Process
}
```

---

### 80. Use Meaningful Variable Names

**❌ Wrong:**

```php
$d = new DateTime();
$u = User::find(1);
$t = $u->posts()->count();
```

**✅ Correct:**

```php
$currentDate = new DateTime();
$user = User::find(1);
$totalPosts = $user->posts()->count();
```

---

## Testing

### 81. Write Unit Tests

**❌ Wrong:**

```php
// No tests
```

**✅ Correct:**

```php
class UserServiceTest extends TestCase {
    public function test_can_create_user() {
        $service = new UserService();
        $user = $service->create([
            'name' => 'John Doe',
            'email' => 'john@example.com',
        ]);

        $this->assertInstanceOf(User::class, $user);
        $this->assertEquals('John Doe', $user->name);
    }
}
```

---

### 82. Use Factories for Test Data

**❌ Wrong:**

```php
public function test_user_can_create_post() {
    $user = User::create([
        'name' => 'Test User',
        'email' => 'test@example.com',
        'password' => bcrypt('password'),
    ]);

    $post = Post::create([
        'user_id' => $user->id,
        'title' => 'Test Post',
        'content' => 'Test Content',
    ]);
}
```

**✅ Correct:**

```php
public function test_user_can_create_post() {
    $user = User::factory()->create();
    $post = Post::factory()->for($user)->create();

    $this->assertEquals($user->id, $post->user_id);
}
```

---

### 83. Use Database Transactions in Tests

**❌ Wrong:**

```php
class UserTest extends TestCase {
    public function test_something() {
        User::create(['name' => 'Test']);
        // Database gets polluted
    }
}
```

**✅ Correct:**

```php
class UserTest extends TestCase {
    use RefreshDatabase; // Or DatabaseTransactions

    public function test_something() {
        User::create(['name' => 'Test']);
        // Automatically rolled back
    }
}
```

---

### 84. Test Edge Cases

**❌ Wrong:**

```php
public function test_can_divide() {
    $result = $this->calculator->divide(10, 2);
    $this->assertEquals(5, $result);
}
```

**✅ Correct:**

```php
public function test_can_divide() {
    $result = $this->calculator->divide(10, 2);
    $this->assertEquals(5, $result);
}

public function test_division_by_zero_throws_exception() {
    $this->expectException(DivisionByZeroError::class);
    $this->calculator->divide(10, 0);
}

public function test_can_divide_negative_numbers() {
    $result = $this->calculator->divide(-10, 2);
    $this->assertEquals(-5, $result);
}
```

---

## Code Quality

### 85. Use Type Declarations Everywhere

**❌ Wrong:**

```php
function calculateTotal($items, $taxRate) {
    $total = 0;
    foreach ($items as $item) {
        $total += $item['price'];
    }
    return $total * (1 + $taxRate);
}
```

**✅ Correct:**

```php
function calculateTotal(array $items, float $taxRate): float {
    $total = 0.0;
    foreach ($items as $item) {
        $total += $item['price'];
    }
    return $total * (1 + $taxRate);
}
```

---

### 86. Avoid Using `else` When Possible

**❌ Wrong:**

```php
function getDiscount($user) {
    if ($user->isPremium()) {
        return 0.20;
    } else {
        return 0.10;
    }
}
```

**✅ Correct:**

```php
function getDiscount(User $user): float {
    if ($user->isPremium()) {
        return 0.20;
    }

    return 0.10;
}
```

---

### 87. Use Ternary Operator Wisely

**❌ Wrong:**

```php
$discount = $user->isPremium() ? ($user->isVip() ? 0.30 : 0.20) : 0.10;
```

**✅ Correct:**

```php
$discount = match(true) {
    $user->isVip() => 0.30,
    $user->isPremium() => 0.20,
    default => 0.10,
};
```

---

### 88. Use Spaceship Operator for Comparisons

**❌ Wrong:**

```php
usort($array, function($a, $b) {
    if ($a == $b) {
        return 0;
    }
    return ($a < $b) ? -1 : 1;
});
```

**✅ Correct:**

```php
usort($array, fn($a, $b) => $a <=> $b);
```

---

### 89. Use Null Coalescing for Default Values

**❌ Wrong:**

```php
$name = isset($user['name']) ? $user['name'] : 'Guest';
```

**✅ Correct:**

```php
$name = $user['name'] ?? 'Guest';
```

---

### 90. Avoid Using `extract()`

**❌ Wrong:**

```php
$data = ['name' => 'John', 'email' => 'john@example.com'];
extract($data);
echo $name; // Where did this come from?
```

**✅ Correct:**

```php
$data = ['name' => 'John', 'email' => 'john@example.com'];
echo $data['name'];
// Or use array destructuring
['name' => $name, 'email' => $email] = $data;
```

---

### 91. Use Strict Comparisons

**❌ Wrong:**

```php
if ($value == 0) {
    // '0', '', null, false all match!
}
```

**✅ Correct:**

```php
if ($value === 0) {
    // Only integer 0 matches
}
```

---

### 92. Use `is_*` Functions for Type Checking

**❌ Wrong:**

```php
if (gettype($value) === 'integer') {
    // ...
}
```

**✅ Correct:**

```php
if (is_int($value)) {
    // ...
}
```

---

### 93. Use `empty()` and `isset()` Correctly

**❌ Wrong:**

```php
if (empty($user->name)) {
    // empty() returns true for '0' too!
}
```

**✅ Correct:**

```php
if (isset($user->name) && $user->name !== '') {
    // More explicit
}
```

---

### 94. Avoid Using Global Variables

**❌ Wrong:**

```php
global $db;

function getUser($id) {
    global $db;
    return $db->query("SELECT * FROM users WHERE id = $id");
}
```

**✅ Correct:**

```php
class UserRepository {
    public function __construct(
        private Database $db
    ) {}

    public function find(int $id): ?User {
        return $this->db->query("SELECT * FROM users WHERE id = :id", ['id' => $id]);
    }
}
```

---

### 95. Use Constants for Configuration

**❌ Wrong:**

```php
if ($file_size > 1048576) {
    // What is 1048576?
}
```

**✅ Correct:**

```php
const MAX_FILE_SIZE = 1024 * 1024; // 1MB

if ($file_size > MAX_FILE_SIZE) {
    // Clear and readable
}
```

---

### 96. Use DocBlocks for Complex Logic

**❌ Wrong:**

```php
function calculate($a, $b, $c) {
    return ($a * $b) + ($c / 2);
}
```

**✅ Correct:**

```php
/**
 * Calculate the weighted score based on two primary values and an adjustment factor.
 *
 * @param float $primaryValue The main calculation value
 * @param float $multiplier The value to multiply against
 * @param float $adjustment The adjustment value (halved in calculation)
 * @return float The calculated weighted score
 */
function calculateWeightedScore(float $primaryValue, float $multiplier, float $adjustment): float {
    return ($primaryValue * $multiplier) + ($adjustment / 2);
}
```

---

### 97. Use Array Destructuring

**❌ Wrong:**

```php
$user = ['John', 'john@example.com', 30];
$name = $user[0];
$email = $user[1];
$age = $user[2];
```

**✅ Correct:**

```php
[$name, $email, $age] = ['John', 'john@example.com', 30];

// Or with associative arrays
['name' => $name, 'email' => $email] = $user;
```

---

### 98. Use Proper Comparison Functions

**❌ Wrong:**

```php
if (strcmp($str1, $str2) == 0) {
    // Equal
}
```

**✅ Correct:**

```php
if ($str1 === $str2) {
    // Equal - clearer and faster
}

// Use strcmp() only for sorting
usort($strings, 'strcmp');
```

---

### 99. Use `count()` vs `empty()` Appropriately

**❌ Wrong:**

```php
if (count($array) > 0) {
    // count() is slower than empty()
}
```

**✅ Correct:**

```php
if (!empty($array)) {
    // Faster
}

// Use count() when you need the actual number
if (count($array) === 5) {
    // ...
}
```

---

### 100. Use Modern Array Functions

**❌ Wrong:**

```php
$result = [];
foreach ($numbers as $number) {
    if ($number % 2 === 0) {
        $result[] = $number * 2;
    }
}
```

**✅ Correct:**

```php
$result = array_map(
    fn($n) => $n * 2,
    array_filter($numbers, fn($n) => $n % 2 === 0)
);

// Or using collection (Laravel)
$result = collect($numbers)
    ->filter(fn($n) => $n % 2 === 0)
    ->map(fn($n) => $n * 2)
    ->toArray();
```

---

## Conclusion

These 100 tips cover the most important aspects of professional PHP development:

- ✅ **Type Safety**: Always use strict types and type declarations
- ✅ **Null Safety**: Leverage null coalescing and nullsafe operators
- ✅ **Modern Features**: Embrace PHP 8.0+ features (match, enums, attributes, etc.)
- ✅ **Security**: Never trust user input, always validate and sanitize
- ✅ **Performance**: Use caching, eager loading, and proper indexing
- ✅ **Code Quality**: Write clean, readable, and maintainable code
- ✅ **Testing**: Always write tests for your code
- ✅ **Laravel Best Practices**: Use the framework's features properly

## Additional Resources

- [PHP Official Documentation](https://www.php.net/docs.php)
- [Laravel Documentation](https://laravel.com/docs)
- [PHP The Right Way](https://phptherightway.com/)
- [Modern PHP](https://modernphp.com/)
- [Laracasts](https://laracasts.com/)

---

**Author**: Professional PHP Developer  
**Last Updated**: December 2025  
**License**: MIT

---

**⭐ If you found this helpful, please star this repository!**
