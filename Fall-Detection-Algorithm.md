   # *Fall Detection Algorithm**

    //fall detection algorithm
	private void Fall(double[] window2) {
		sumText.setText("Working");
        int tmax = 1;
		int tmin = 1;
		int i = 1;
		diff[1] = window2[0];
		for (i = 2; i < 500; i++) {
			diff[i] = window2[i - 1] - window2[i - 2];
		}
		double max = diff[1];
		double min = diff[1];
		for (i = 1; i < 500; i++) {
			if (max < diff[i])
				tmax = i;
			if (min > diff[i])
				tmin = i;
		}
		double cha = window2[tmax - 1] - window2[tmin - 1];
		if ((cha < 2 * 9.8) || tmax < tmin) {
			tmin = 0;
			tmax = 0;
		} else if (cha > 2 * 9.8) {
			sumText.setText("FALL!");
            sensorManager.unregisterListener(threeParamListener);

            this.finish();
            Intent it=new Intent(AccelActivity.this,AlertActivity.class);
			startActivity(it);


		}
	}

![Algorithm](https://github.com/liuyiming091/falldetector/blob/master/image.png)