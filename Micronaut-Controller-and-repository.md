## Step 3 - Controller and repository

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