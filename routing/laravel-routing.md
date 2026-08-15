===============Tyeps of Routes=============
Route::get('/',function(){
    return '<form action="my/any/route" method="post">
    <input type="hidden" name="_method" value="delete"/>
    '. csrf_field().'
    <input type="submit" value="go" />
    </form>';
});

Route::any('my/any/route', function(){
return '<h1>Go TO My Any Route</h1>';
});

Route::delete('mydelete', function(){
return '<h1>Go TO My Delete</h1>';
});

Route::patch('mypatch', function(){
return '<h1>Go TO My Patch</h1>';
});


Route::put('mydata', function(){
return '<h1>Go TO My Data</h1>';
});


Route::post('data', function(){
return '<h1>Go TO Learn Laravel</h1>';
});


==========Route Constraint================

Route::get('edit/{id}/{name}',function( $id , $name){
    return 'Edit Record Id = ' .$id . " & Name =" .$name;
})->where(['id'=>['0-9+'] , 'name'=>['a-z+']]);



=============to collect group of routes(Prefix)=============

1
Route::prefix('product')->group(function(){
    Route::get('create',fn()=>'create product');
    Route::get('edit',fn()=>'edit product');
});
or 2
Route::group(['prefix'=>'product'],function(){
    Route::get('create',fn()=>'create product');
    Route::get('edit',fn()=>'edit product');
});

=============if Route not found====================
Route::fallback(function(){
   return redirect('/');
});

==============================Named Route======================
Route::get('my/data',fn()=>view('my_data'));
Route::post('recieve/data{id}',function($id){
return'welcome To receive data & id ='.$id;
})->name('recieve');



================================Controller=====================================
Way 1)
Route::controller(ExapmleController::class)->group(function(){
    Route::get('my/data','my_data');
});

Way 2 (better))
Route::get('example',[ExapmleController::class , 'my_data']);


====================Enum Binding============================
enum Section: string
{
    case pho ='phone';
    case comp='computer';
    case dev = 'device';

}

Route::get('sections/{section}',function(Section $section){
return $section->value;
});

========================Middle ware=====================================

Route::middleware('auth')->get('data',fn()=>'My data');

Route::middleware('guest')->get('data',fn()=>'My data');
Or
Route::get('data',fn()=>'My data')->middleware('guest');
Or

Route::middleware('auth')->group(function(){
Route::get('data',fn()=>'My data');
});
or
Route::group(['middleware'=>'guest'],function(){
Route::get('data',fn()=>'My data');
});

===========================Route Recourse ===================================

Route::resource('examplecrud',CRUD_controller::class);
Route::get('show/softDelete',[CRUD_controller::class,'showDelete']);
Route::delete('force/delete/{id}',[CRUD_controller::class , 'forceDelete'])->name('forceDelete');
Route::post('restore/{id}',[CRUD_controller::class , 'restore'])->name('restore');
Route::get('relation',[CRUD_controller::class,'relation']);
