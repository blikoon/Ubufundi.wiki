* MinSdk : 10 (Because of glide)
* Glide takes care of the heavy lifting in loading images
* et up a recycler view as you would normaly do. Previous apps have enough examples on that
* The work is done in onBindViewHolder where you give the link to the image to be downloaded and the place holder where it will be placed.
```java
    public void onBindViewHolder(ImageViewHolder holder, int position) {
            Glide.with(MainActivity.this)
                    .load(strArray[position])
                    .diskCacheStrategy(DiskCacheStrategy.RESULT)
                    .centerCrop()
                    .placeholder(R.drawable.ic_cloud_download_black_24dp)
                    .error(R.drawable.ic_warning_black_24dp)
                    .crossFade()
                    .into(holder.image);
        }
```          
* Remember to clear that data of the image when it gets out of the view
```java
   public void onViewRecycled(ImageViewHolder holder) {
            super.onViewRecycled(holder);
            Glide.clear(holder.image);
        }
```  
* This brings in great optimizations for example in killing connections downloading images that are out of the view.
* To be good citizens, we also provide local resources to show if there has been an error and if the image is in the process of being downloaded:
```java
   .error(R.drawable.ic_warning_black_24dp)
```
* Relevant files:
  * https://github.com/blikoon/Ubufundi/blob/master/App3.4.0/app/src/main/java/com/blikoon/app340/MainActivity.java
* Direct Link to the app:
  * https://github.com/blikoon/Ubufundi/tree/master/App3.4.0