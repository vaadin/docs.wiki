# Admonitions should have a title

**DO**
```asciidoc
[WARNING]
.Vaadin endpoints depend on Spring Boot auto configuration.
They do not work if the auto configuration is disabled, for example, when you use `@EnableWebMvc`.
```
![admonition-without-a-title](https://user-images.githubusercontent.com/22416150/107651598-5c9bd280-6c88-11eb-9895-ce8171969c47.png)

**DON'T**
```asciidoc
[WARNING]
Vaadin endpoints depend on Spring Boot auto configuration.
They do not work if the auto configuration is disabled, for example, when you use `@EnableWebMvc`.
```
![admonition-with-a-title](https://user-images.githubusercontent.com/22416150/107651605-5dccff80-6c88-11eb-823d-1316d16966d8.png)