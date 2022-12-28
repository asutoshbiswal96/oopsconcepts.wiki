****1]Container with most water:****
int maxArea(vector<int>& height) {
	int start = 0;
	int end = height.size() - 1;
	int maxsofar = 0;
	while (start < end) {
		maxsofar = max(min(height[start], height[end]) * (end - start), maxsofar);
		if (height[start] < height[end]) {
			start++;
		}
		else 
		{
			end--;
		}
	}
	return maxsofar;
}
