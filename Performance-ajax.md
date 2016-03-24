## Improving performance with AJAX and data caching

WComponents assumes the worst case for many user interactions where actions are involved and will perform https POST to the server and replace the entire page. Many WComponents support smarter modes of operation, and there is additional support to let applications mark different areas of their UI for dynamic updates using AJAX.

### Component operating modes

Many components offer several operating modes. These modes can be used to tune the performance of the user interface to particular use cases, without the need to alter any application logic. See [[Ajax modes]] for more details.

## Updating arbitrary UI areas using AJAX

In addition to the AJAX modes provided by individual components, it is possible to update arbitrary sections of the UI
when the user interacts with certain components. This is done using [[WAjaxControl]].

## Data lists

Complex user interfaces may have lists which contain hundreds of items and these lists may be repeated several times within a process. [[DataLists]] provides a mechanism to cache these large data sets on the client to improve performance.
