In our project, we want to maintain inheritance from different system exceptions while needing domain-specific categorization. That's why we chose to implement a [Marker interface pattern](https://en.wikipedia.org/wiki/Marker_interface_pattern) even if it can lead to questions and risks. Using marker interfaces for exception categorization in C# presents both technical trade-offs and philosophical debates. 

1. **Marker Interface Benefits**  
   For example, the `IBusinessTransformerException` interface enables:
   ```csharp
   try { ... }
   catch (IBusinessTransformerException ex) // Catch all domain exceptions
   ```
   - **Type Safety**: Compile-time verification of domain exceptions
   - **Non-Intrusive**: Doesn’t interfere with existing inheritance (e.g., `FormatException`)
   - **Reflection Efficiency**: Faster than attribute checks (`is` vs `GetCustomAttribute`)

2. **Guideline Violations**  
   - **Conceptual Misalignment**: Interfaces traditionally define contracts, not metadata

---

### Alternatives Analysis
| Approach                | Pros                                  | Cons                                  |
|-------------------------|---------------------------------------|---------------------------------------|
| **Marker Interface**    | Simple catch blocks; No reflection   | Violates .NET design guidelines[9]    |
| **Base Class**          | Idiomatic; Supports shared logic     | Requires breaking system inheritance[1][6] |
| **Custom Attribute**    | .NET-recommended; Flexible metadata  | Reflection overhead; No compile checks[3][8] |

---

### Long-Term Considerations
- If the codebase guideline compliance is critical, we will need to transition to attributes gradually:
  ```csharp
  [AttributeUsage(AttributeTarget.Class)]
  public class BusinessTransformerExceptionAttribute : Attribute { }

  [BusinessTransformerException]
  public class BusinessTransformerFormatException : FormatException { ... }
  ```

But this will be at the cost of a lot of boilerplate if we want to catch exceptions and performance problems : 
```csharp
try { ... }
catch (Exception ex) when (ex.GetType().GetCustomAttribute<BusinessTransformerExceptionAttribute>() != null)
```
---

### Conclusion

Links read:
- https://blog.ndepend.com/marker-interface-isnt-pattern-good-idea/
- https://learn.microsoft.com/en-us/dotnet/api/system.exception?view=net-9.0
- https://www.reddit.com/r/csharp/comments/uasp3x/ever_considered_using_empty_interfaces/
- https://www.matthewathomas.com/programming/2022/09/08/marker-interface-not-evil.html
- https://dzone.com/articles/marker-interface-isnt-a-pattern-or-a-good-idea
- https://en.wikipedia.org/wiki/Marker_interface_pattern
- https://stackoverflow.com/questions/1023068/what-is-the-purpose-of-a-marker-interface
- https://softwareengineering.stackexchange.com/questions/152802/is-it-bad-practice-to-use-an-interface-for-categorization-only
- https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1040