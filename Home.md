Ajax Pagination Library for Codeigniter

<?php  if (!defined('BASEPATH')) exit('No direct script access allowed');
/**
 * Pagination Class
 *
 * @package		CodeIgniter
 * @link		http://codeigniter.com/user_guide/libraries/pagination.html
 *
 * Modified by CodexWorld.com
 * @Ajax pagination functionality has added with this library.
 * @It will helps to integrate Ajax pagination with loading image in CodeIgniter application.
 * @TutorialLink http://www.codexworld.com/ajax-pagination-in-codeigniter-framework/
 */
class Ajax_pagination{

	var $base_url           = ''; // The page we are linking to
	var $base_url_premium   = ''; // The page we are linking to
	var $base_url_free      = ''; // The page we are linking to
	var $total_rows  		= ''; // Total number of items (database results)
	var $per_page	 		= 10; // Max number of items you want shown per page
	var $num_links			=  2; // Number of "digit" links to show before/after the currently viewed page
	var $cur_page	 		=  0; // The current page being viewed
	var $first_link   		= '';
	var $next_link			= '<span class="glyphicon glyphicon-menu-right" aria-hidden="true"></span>';
	var $prev_link			= '<span class="glyphicon glyphicon-menu-left" aria-hidden="true"></span>';
	var $last_link			= '';
	var $uri_segment		= 3;
	var $full_tag_open		= '<ul class="pagination pull-right nomargin">';
	var $full_tag_close		= '</ul>';
	var $first_tag_open		= '';
	var $first_tag_close	= '';
	var $last_tag_open		= '';
	var $last_tag_close		= '';
	var $cur_tag_open		= '<li class="active"><a href="#">';
	var $cur_tag_close		= '</a></li>';
	var $next_tag_open		= '<li class="next">

                                    ';
	var $next_tag_close		= '</li>';
	var $prev_tag_open		= '<li class="previous">
                                ';
	var $prev_tag_close		= '</li>';
	var $num_tag_open		= '<li>';
	var $num_tag_close		= '</li>';
	var $target             = '';
	var $target_premium     = '';
	var $target_free        = '';
        var $anchor_class		= '';
        var $show_count         = false;
        var $link_func          = 'getData';

        var $loading            = '.loading';



	/**
	 * Constructor
	 * @access	public
	 * @param	array	initialization parameters
	 */
	function CI_Pagination($params = array()){
		if (count($params) > 0){
			$this->initialize($params);
		}
		log_message('debug', "Pagination Class Initialized");


	}

	/**
	 * Initialize Preferences
	 * @access	public
	 * @param	array	initialization parameters
	 * @return	void
	 */
	function initialize($params = array()){
		//echo "<pre>"; print_r($params); //die;
		if (count($params) > 0){
			foreach ($params as $key => $val){
				if (isset($this->$key)){
					$this->$key = $val;
				}
			}
		}

		// Apply class tag using anchor_class variable, if set.
		if ($this->anchor_class != ''){
			$this->anchor_class = 'class="' . $this->anchor_class . '" ';
		}
	}

	/**
	 * Generate the pagination links
	 * @access	public
	 * @return	string
	 */
	function create_links(){
		// If our item count or per-page total is zero there is no need to continue.
		if ($this->total_rows == 0 OR $this->per_page == 0){
		   return '';
		}

		// Calculate the total number of pages
		$num_pages = ceil($this->total_rows / $this->per_page);

		// Is there only one page? Hm... nothing more to do here then.
		if ($num_pages == 1){
            $info = 'Showing : ' . $this->total_rows;
			return $info;
		}

		// Determine the current page number.
		$CI =& get_instance();
		if ($CI->uri->segment($this->uri_segment) != 0){
			$this->cur_page = $CI->uri->segment($this->uri_segment);

			// Prep the current page - no funny business!
			$this->cur_page = (int) $this->cur_page;
		}

		$this->num_links = (int)$this->num_links;

		if ($this->num_links < 1){
			show_error('Your number of links must be a positive number.');
		}

		if ( ! is_numeric($this->cur_page)){
			$this->cur_page = 0;
		}

		// Is the page number beyond the result range?
		// If so we show the last page
		if ($this->cur_page > $this->total_rows){
			$this->cur_page = ($num_pages - 1) * $this->per_page;
		}

		$uri_page_number = $this->cur_page;
		$this->cur_page = floor(($this->cur_page/$this->per_page) + 1);

		// Calculate the start and end numbers. These determine
		// which number to start and end the digit links with
		$start = (($this->cur_page - $this->num_links) > 0) ? $this->cur_page - ($this->num_links - 1) : 1;
		$end   = (($this->cur_page + $this->num_links) < $num_pages) ? $this->cur_page + $this->num_links : $num_pages;

		// Add a trailing slash to the base URL if needed


            if($this->target == '#excellent')
	    {
	    	$this->base_url = rtrim($this->base_url, '/') .'/';
	    }
	    if($this->target_premium == '#premium')
	    {
	    	$this->base_url_premium = rtrim($this->base_url_premium, '/') .'/';
	    }
	    if($this->target_free == '#free')
	    {
	    	$this->base_url_free = rtrim($this->base_url_free, '/') .'/';
	    }




  		// And here we go...
		$output = '';

		// SHOWING LINKS
		if ($this->show_count){
			$curr_offset = $CI->uri->segment($this->uri_segment);
			$info = 'Showing ' . ( $curr_offset + 1 ) . ' to ' ;

			if( ( $curr_offset + $this->per_page ) < ( $this->total_rows -1 ) )
			$info .= $curr_offset + $this->per_page;
			else
			$info .= $this->total_rows;

			$info .= ' of ' . $this->total_rows . ' | ';

			$output .= $info;
		}

		// Render the "First" link
		if  ($this->cur_page > $this->num_links){
			$output .= $this->first_tag_open
					. $this->getAJAXlink( '' , $this->first_link)
					. $this->first_tag_close;
		}

		// Render the "previous" link
		if  ($this->cur_page != 1){
			$i = $uri_page_number - $this->per_page;
			if ($i == 0) $i = '';
			$output .= $this->prev_tag_open
					. $this->getAJAXlink( $i, $this->prev_link )
					. $this->prev_tag_close;
		}

		// Write the digit links
		for ($loop = $start -1; $loop <= $end; $loop++){
			$i = ($loop * $this->per_page) - $this->per_page;
			if ($i >= 0){
				if ($this->cur_page == $loop){
					$output .= $this->cur_tag_open.$loop.$this->cur_tag_close; // Current page
				}else{
					$n = ($i == 0) ? '' : $i;
					$output .= $this->num_tag_open
						. $this->getAJAXlink( $n, $loop )
						. $this->num_tag_close;
				}
			}
		}

		// Render the "next" link
		if ($this->cur_page < $num_pages){
			$output .= $this->next_tag_open
				. $this->getAJAXlink( $this->cur_page * $this->per_page , $this->next_link )
				. $this->next_tag_close;
		}

		// Render the "Last" link
		if (($this->cur_page + $this->num_links) < $num_pages){
			$i = (($num_pages * $this->per_page) - $this->per_page);
			$output .= $this->last_tag_open . $this->getAJAXlink( $i, $this->last_link ) . $this->last_tag_close;
		}

		// Kill double slashes.  Note: Sometimes we can end up with a double slash
		// in the penultimate link so we'll kill all double slashes.
		$output = preg_replace("#([^:])//+#", "\\1/", $output);

		// Add the wrapper HTML if exists
		$output = $this->full_tag_open.$output.$this->full_tag_close;
		?>
        <script>
        function getData(page){
        	

            $.ajax({
                method: "POST",
                url: "<?php echo $this->base_url; ?>"+page,
                data: { page: page },
                beforeSend: function(){
                    $('<?php echo $this->loading; ?>').show();
                },
                success: function(data){

                    $('<?php echo $this->loading; ?>').hide();
                    $('<?php echo $this->target; ?>').html(data);
                }
            });
        }
         function getData1(page){

         	
            $.ajax({
                method: "POST",
                url: "<?php echo $this->base_url_premium; ?>"+page,
                data: { page: page },
                beforeSend: function(){
                    $('<?php echo $this->loading; ?>').show();
                },
                success: function(data){
                    console.log('<?php echo $this->target_premium; ?>');
                    $('<?php echo $this->loading; ?>').hide();
                    $('<?php echo $this->target_premium; ?>').html(data);
                }
            });
        }
        /** 
        * 
         * @param {type} page
         * @returns {undefined}         */
         function getData2(page){
         	
            $.ajax({
                method: "POST",
                url: "<?php echo $this->base_url_free; ?>"+page,
                data: { page: page },
                beforeSend: function(){
                    $('<?php echo $this->loading; ?>').show();
                },
                success: function(data){
                    $('<?php echo $this->loading; ?>').hide();
                    $('<?php echo $this->target_free; ?>').html(data);
                }
            });
        }

        </script>
        <?php
		return $output;
	}
        
        /**
         * 
         * @param type $count
         * @param type $text
         * @return type
         */
	function getAJAXlink($count, $text) {
        $pageCount = $count?$count:0;

            // function call using target 
	    if($this->target == '#excellent')
	    {
	    	$this->link_func = 'getData';
                return '<a href="javascript:void(0);"' . $this->anchor_class . ' onclick="'.$this->link_func.'('.$pageCount.')">'. $text .'</a>';
	    }
	    if($this->target_premium == '#premium')
	    {
	    	$this->link_func = 'getData1';
                return '<a href="javascript:void(0);"' . $this->anchor_class . ' onclick="'.$this->link_func.'('.$pageCount.')">'. $text .'</a>';
	    }
	    if($this->target_free == '#free')
	    {
	    	$this->link_func = 'getData2';
                return '<a href="javascript:void(0);"' . $this->anchor_class . ' onclick="'.$this->link_func.'('.$pageCount.')">'. $text .'</a>';
	    }
            return '<a href="javascript:void(0);"' . $this->anchor_class . ' onclick="'.$this->link_func.'('.$pageCount.')">'. $text .'</a>';

	}

}
// END Pagination Class

Controller code 

<?php
defined('BASEPATH') OR exit('No direct script access allowed');

class Home extends MY_Controller {

  public function __construct() {
      parent::__construct();
       $this->load->library('Ajax_pagination');
       $this->perPage = 3;
      // Load Model..
      $this->load->model('home_model');
  }

	/**
	 * Index Page for this controller.
	 *
	 */
	public function index()
	{
            $data = array();

            // excellence pagination

            $totalRecExcellence = $this->home_model->getAllHotels('',1,array('user'),'',array('hotel.id' => 'desc'),'','yes');

            $configExcellence['target']      = '#excellent';
            $configExcellence['base_url']    = site_url('home/ajaxExcellenceHotels');
            $configExcellence['total_rows']  = $totalRecExcellence;
            $configExcellence['per_page']    = $this->perPage;



            $this->ajax_pagination->initialize($configExcellence);


              $data['excellence_page_links'] = '';
            if($totalRecExcellence > $this->perPage   )
            {
             $data['excellence_page_links'] = $this->ajax_pagination->create_links();
            }

            $data['excellence_hotels'] = $this->home_model->getAllHotels('',1,array('user'),$this->perPage,array('hotel.id' => 'desc'));

            // premium pagination

             $totalRecPremium = $this->home_model->getAllHotels('',2,array('user'),'',array('hotel.id' => 'desc'),'','yes');

            $configPremium['target_premium']      = '#premium';
            $configPremium['base_url_premium']    = site_url('home/ajaxPremiumHotels');
            $configPremium['total_rows']  = $totalRecPremium;
            $configPremium['per_page']    = $this->perPage;


            $this->ajax_pagination->initialize($configPremium);


             $data['premium_page_links'] = '';

            if($totalRecPremium >  $this->perPage  )
            {
             $data['premium_page_links'] = $this->ajax_pagination->create_links();
            }

            $data['premium_hotels'] = $this->home_model->getAllHotels('',2,array('user'),$this->perPage,array('hotel.id' => 'desc'));


            // freemium pagination

            $totalRecFreemium = $this->home_model->getAllHotels('',3,array('user'),'',array('hotel.id' => 'desc'),'','yes');

            $configFreemium['target_free']      = '#free';
            $configFreemium['base_url_free'] = site_url('home/ajaxFreemiumHotels');
            $configFreemium['total_rows']  = $totalRecFreemium;
            $configFreemium['per_page']    = $this->perPage;


            $this->ajax_pagination->initialize($configFreemium);


             $data['freemium_page_links'] = '';
            if(  $totalRecFreemium > $this->perPage )
            {
             $data['freemium_page_links'] = $this->ajax_pagination->create_links();
            }

            $data['freemium_hotels'] = $this->home_model->getAllHotels('',3,array('user'),$this->perPage,array('hotel.id' => 'desc'));

            //echo "<pre>"; print_r($data); die;

            $this->template->write_view('contain_area','/home/index', $data, TRUE);

            $this->template->render();

       }

  function ajaxExcellenceHotels()
    {
 
        $page = $this->input->post('page');
        if(!$page){
            $offset = 0;
        }else{
            $offset = $page;
        }
        //total rows count
        $totalRec = $this->home_model->getAllHotels('',1,array('user'),'',array('hotel.id' => 'desc'),'','yes');

        //pagination configuration
         $configExcellence['target']      = '#excellent';
        $configExcellence['target_premium'] = '#premium';
        $configExcellence['target_free']  = '#free';
        $configExcellence['base_url']    = site_url('home/ajaxExcellenceHotels/');
        $configExcellence['base_url_premium']    = site_url('home/ajaxPremiumHotels/');
        $configExcellence['base_url_free']    = site_url('home/ajaxFreemiumHotels/');
        $configExcellence['total_rows']  = $totalRec;
        $configExcellence['per_page']    = $this->perPage;

        $this->ajax_pagination->initialize($configExcellence);
        //get the posts data

       $data['excellence_hotels'] =  $this->home_model->getAllHotels('',1,array('user'),$this->perPage,array('hotel.id' => 'desc'),$offset);

       $data['excellence_page_links'] = $this->ajax_pagination->create_links();

        //load the view
        $this->load->view('home/ajax-excellence-hotels', $data, false);
    }

    function ajaxPremiumHotels()
    {
        
        $page = $this->input->post('page');
        if(!$page){
            $offset = 0;
        }else{
            $offset = $page;
        }
        //total rows count
        $totalRec = $this->home_model->getAllHotels('',2,array('user'),'',array('hotel.id' => 'desc'),'','yes');

        //pagination configuration
        $configPremium['target']      = '#excellent';
        $configPremium['target_premium'] = '#premium';
        $configPremium['target_free']  = '#free';
        $configPremium['base_url']    = site_url('home/ajaxExcellenceHotels/');
        $configPremium['base_url_free']    = site_url('home/ajaxFreemiumHotels/');
        $configPremium['base_url_premium']    = site_url('home/ajaxPremiumHotels/');
        $configPremium['total_rows']  = $totalRec;
        $configPremium['per_page']    = $this->perPage;



        $this->ajax_pagination->initialize($configPremium);
        //get the posts data

       $data['premium_hotels'] =  $this->home_model->getAllHotels('',2,array('user'),$this->perPage,array('hotel.id' => 'desc'),$offset);
      
        //load the view
        $this->load->view('home/ajax-premium-hotels', $data, false);
    }

    function ajaxFreemiumHotels()
    {
       
        $page = $this->input->post('page');
        if(!$page){
            $offset = 0;
        }else{
            $offset = $page;
        }
        //total rows count
        $totalRec = $this->home_model->getAllHotels('',3,array('user'),'',array('hotel.id' => 'desc'),'','yes');

        //pagination configuration
        $configFreemium['target']      = '#excellent';
        $configFreemium['target_premium'] = '#premium';
        $configFreemium['target_free']  = '#free';
        $configFreemium['base_url']    = site_url('home/ajaxExcellenceHotels/');
        $configFreemium['base_url_free']    = site_url('home/ajaxFreemiumHotels/');
        $configFreemium['base_url_premium']    = site_url('home/ajaxPremiumHotels/');

        $configFreemium['total_rows']  = $totalRec;
        $configFreemium['per_page']    = $this->perPage;


        $this->ajax_pagination->initialize($configFreemium);
        //get the posts data

       $data['freemium_hotels'] =  $this->home_model->getAllHotels('',3,array('user'),$this->perPage,array('hotel.id' => 'desc'),$offset);

       $data['freemium_page_links'] = $this->ajax_pagination->create_links();

        //load the view
        $this->load->view('home/ajax-freemium-hotels', $data, false);
    }

}

// in view file 

<div role="tabpanel" class="tab-pane fade" id="excellent">

// html data
<div class="clearfix pagination-wrap">
        <?php echo $excellence_page_links;?>
      </div>

</div>
 <div role="tabpanel" class="tab-pane fade" id="premium">

// html data
<div class="clearfix pagination-wrap">
        <?php echo $premium_page_links;?>
      </div>

</div>
  <div role="tabpanel" class="tab-pane fade" id="free">

// html data
<div class="clearfix pagination-wrap">
        <?php echo $freemium_page_links;?>
      </div>
</div>
