# Reflection and Localization

The exercise extends a JavaFX game with a universal editing dialog based on Java Reflection and text localization.

## Features

- **Reflection editor**: The dialog loads JavaBean properties through `Introspector` and `PropertyDescriptor`.
- **`@MyEdit` annotation**: Determines visibility and read-only mode for edited properties.
- **ResourceBundle**: Property labels are prepared for English and Czech.
- **Scores in JPA**: Scores can be stored as an entity, and the difficulty enum is stored as text.
