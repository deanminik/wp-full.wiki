**This code was not tested, it just copied from another project **

<?php
	/**
	 * The template for displaying all pages.
	 *
	 * @package Betheme
	 * @author Muffin group
	 * @link http://muffingroup.com
	 */

	get_header();
	//
	if( is_page( 597 ) ){
		//Página gracias
		?>
		<script type="text/javascript">
			//variables
			//funciones
			function redireccionar(){
				//hacemos que se redireccione a la página anterior después de 5 segundos
				setTimeout(function(){
					window.history.go(-1);//redirecciona a la página anterior
				}, 5000);
			}
			//document ready
			jQuery(document).ready(function(){
				redireccionar();
			});
		</script>
		<?php
	}//end if( is_page( 597 ) )
?>