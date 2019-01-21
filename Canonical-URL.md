To set canonical URL, set `@public_page_canonical_url` in the controller action.

```ruby
@article = Article.find(params[:id])
@public_page_canonical_url = another_url(@article)
```