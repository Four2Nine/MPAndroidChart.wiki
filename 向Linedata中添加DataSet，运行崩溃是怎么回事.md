在一个LineChart中绘制一个或多个Dataset，如果添加的Dataset为空，就会出现致命错误。解决方法很简单：在向data添加dataset时，给予一个初始值，这样APP就不会崩溃了。
```Java
//...
LineData data = lineChart.getData();
ArrayList<Entry> yVals = new ArrayList<>();
yVals.add(new Entry(i, 0f));
LineDataSet set = new LineDataSet(yVals, label);
data.addDataSet(set);
data.notifyDataChanged();
lineChart.notifyDataSetChanged();
lineChart.invalidate();
//...
```
