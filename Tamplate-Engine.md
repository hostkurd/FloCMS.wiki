FloCMS templating engine provides a powerful and expressive syntax for building views. Here's a summary of common Blade syntaxes:

## 1. Displaying Data:
**Escaped Data:**
This automatically escapes HTML entities, preventing XSS attacks. Unescaped Data.
```html
  <p> this is Title: {{ $variable }} </p>
```
**Unescaped Data:**
Use with caution, as it can be a security risk if the data comes from user input.
```html
  <p> this is Title: {!! $variable !!} </p>
```

## 2. Control Structures:
FLO Template Engine provides directives for common PHP control structures, making templates cleaner. if statements.

### Condition:

```php
    @if ($condition)
        // Content if true
    @elseif ($anotherCondition)
        // Content if another condition is true
    @else
        // Content if all conditions are false
    @endif
```

### Loops:

* **foreach**
```php
    @foreach ($items as $item)
       // Content for each item
    @endforeach
```

* **for:**
```php
    @for ($i = 0; $i < 10; $i++)
        // Content for each iteration
    @endfor
```

* **while:**
```php
    @while ($condition)
        // Looping content
    @endwhile
```

* **forelse:**
```php
    @forelse ($items as $item)
        // Content if items exist
    @empty
        // Content if items are empty
    @endforelse
```

## 3. Raw PHP:

* **Get Config Data**
```php
    @php
       // PHP code here
    @endphp
```

## 4. Other Directives:

* **Get Config Data**
```php
    @config($data)
```

* **Get Language Data**

Get the translated language word..
```php
    @lang($word)
```