1. RecyclerView

2. The most important classes of the RecyclerView API

* **RecyclerView.ViewHolder** Holds all sub views that depend on the current item’s data
  1. itemView, rootView of viewHolder
* **RecyclerView.Adapter** 
* **RecyclerView.LayoutManager** Places items within the available area
  1. LinearLayoutManager, GridLayoutManager, StaggeredGridLayoutManager
  2. Be responsible for attaching, measuring, and laying out all the child views it needs in real-time. 
* **RecyclerView.ItemDecoration** Draws decorations around or on top of each item’s view
* **RecyclerView.ItemAnimator** Animates items when they are added, removed or reordered