Email templates allow accounts to edit and customize the text inside of all mailers coded to do so.

An email template consists of the following fields:

| field             | type   | description                                                                                                                    |
|-------------------|--------|--------------------------------------------------------------------------------------------------------------------------------|
| mailer            | string | class name of mailer                                                                                                           |
| action            | string | name of the mailer action                                                                                                      |
| subject_*         | string | traco-translated email subject                                                                                                 |
| body_html_*       | text   | traco-translated rich text content, editable via redactor in console                                                           |
| body_text_*       | text   | traco-translated plain text content                                                                                            |
| required_keywords | jsonb  | array of keywords which must be included within body_html_* and body_text_* fields usually something like a password reset URL |
| optional_keywords | jsonb  | array of keywords which can be used within body/subject fields usually something like user email, order payment URL            |
| title             | string | title used in console lists                                                                                                    |