Creating Menu
One：
   public boolean onCreateOptionsMenu(Menu menu){
       MenuInflater inflater = getMenuInfalter();
       inflater.inflate(R.menu.menu,menu);
       return true;
   }
Two:
   public boolean onCreateOptionsMenu(Menu menu){
       menu.add(0,0,0,R.string.ok);
       menu.add(0,1,1,R.string.back);
    }

Listen menu event

@Override
public boolean onOptionsItemSelected(MenuItem item){
    switch(item.getItemId()){
    ....
    }
}
