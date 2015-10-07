# Counting Characters - It's harder than you think!

## TextArea and MaxLength
Modern browsers allow developers to restrict the maximum number of characters the user may enter into a [textarea] (http://www.w3.org/TR/html5/forms.html#attr-textarea-maxlength) by setting the `maxlength` attribute.

For example here is a simple HTML snippet which creates a form with a single textarea that only allows 200 characters:

```html
<form action="" method="post">
	<textarea maxlength="200"></textarea>
	<input type="submit"/>
</form>
```
