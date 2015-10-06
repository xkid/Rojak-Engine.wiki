## TinyButStrong Cheat Sheet
	
    ============================
    SINGLE SHOW
    ============================
    [onshow.msg;strconv=no;noerr;] - Show PHP $msg variable

    Example :
    PHP					HTML
    $amount				[onshow.amount;noerr;strconv=no;magnet=a]
    $task['monday']		[onshow.task.monday;noerr]
    $obj->param			[onshow.obj.param;noerr]

	
    ============================
    Single Dimension ARRAY
    ============================
    [blk1.#] 	- KeyIndex / Total count of Array
    [blk1.key] 	- Array Key
    [blk1.val] 	- Array Value
	
    Example :
    PHP
    $array_type1 = array('France'=>33, 'England'=>44, 'Spain'=>34, 'Italy'=>39, 'Deutchland'=>49);
    $TBS->MergeBlock('blk1',$array_type1);
		
    HTML
    [blk1.#] = 5
    [blk1.key] 	= France
    [blk1.val] 	= 33


    ============================
    Two Dimension Array
    ============================
    [blk1.#] 	- KeyIndex / Total count of Array
    [blk1.key]  - Array Key

    Example : 
    PHP
    $array_type2[] = array('res_name'=>'Marie', 'res_score'=>300, 'res_date'=>'2003-01-10');
    $array_type2[] = array('res_name'=>'Eric', 'res_score'=>215, 'res_date'=>'2003-01-10');
    $array_type2[] = array('res_name'=>'Mark', 'res_score'=>180, 'res_date'=>'2003-01-10');

    HTML 
    [blk2.#]=1	[blk2.res_name;block=tr]=Marie	[blk2.res_score]=300	[blk2.res_date;frm='mm-dd-yy']=01-10-03
    [blk2.#]=2	[blk2.res_name;block=tr]=Eric	[blk2.res_score]=215	[blk2.res_date;frm='mm-dd-yy']=01-10-03