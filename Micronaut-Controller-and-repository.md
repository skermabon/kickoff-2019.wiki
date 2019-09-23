## Step 3 - Controller and repository

We adding a controller, and a repository for managing Comicbook.

### Add an endpoint

```java
@Controller("/comicbook/v1/comicbooks")
public class ComicbookController implements ComicbookOperations {

    @Override
    public HttpResponse<List<Comicbook>> list() {
        return HttpResponse.noContent();
    }
}
```

### Add a repository

```java

```
