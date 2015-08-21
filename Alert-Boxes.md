There are three types of alert boxes: success, error, and info. To show an alert box, add the following to your model (in your controller):

To show an error box:  
`model.addAttribute("show_error_alert", true);`  
`model.addAttribute("error_alert_msg", "Alert message");`  

To show a success box:  
`model.addAttribute("show_success_alert", true);`  
`model.addAttribute("success_alert_msg", "Alert message");`

To show an info box:  
`model.addAttribute("show_info_alert", true);`  
`model.addAttribute("info_alert_msg", "Alert message");`

