Running the latest from trunk as of this afternoon, and running redmine 1.2.1.stable. This was working fine before I installed the plugin.

Here's the log:

`Processing IssuesController#new (for 50.0.92.177 at 2011-08-30 19:20:38) [GET]`
`Parameters: {"project_id"=>"midolman", "action"=>"new", "controller"=>"issues"}`
`Rendering template within layouts/base`
`Rendering issues/new`

`ActionView::TemplateError (undefined method `to_date' for nil:NilClass) on line #38 of app/views/issues/_form.rhtml:`
`35:`


`36: <% end %>`
`37: `
`38: <%= call_hook(:view_issues_form_details_bottom, { :issue => @issue, :form => f }) %>`
`39: `
`40: <%= wikitoolbar_for 'issue_description' %>`

***

comments