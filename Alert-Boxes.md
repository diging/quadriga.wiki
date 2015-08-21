There are three types of alert boxes: success, error, and info. To show an alert box, add the following to your model (in your controller):

To show an error box:
`model.addAttribute("show_error_alert", true);`

To show a success box:
`model.addAttribute("show_success_alert", true);`

To show an info box:
`model.addAttribute("show_info_alert", true);`

To set the alert text:
`model.addAttribute("alert_msg", "Alert message");`