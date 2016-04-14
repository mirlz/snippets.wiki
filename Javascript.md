## Reusable Functions ##

### Warning Message (based on Bootstrap) ### 
** Objective **- Errors can be passed in and a error message (from Bootstrap) will be generated, comes with dismissable button, and will fade out after certain time)

	function createAlertPop(message, dest, error) {
		var alertState = 'alert-success';
		var button = '<button type="button" class="close" data-dismiss="alert" aria-hidden="true">×</button>';

		if (typeof error !== "undefined"){
			alertState = 'alert-danger';
		}

		var outputMsg = '<div class="alert alert-dismissable '+alertState+'">' + button + message + '</div>';

		$(outputMsg).hide().fadeIn('400').prependTo(dest).delay('5500').fadeOut(400, function(){
			$(this).remove();
		});

	}