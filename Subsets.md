
```
public class Solution {
    
    /*
     * @param nums: A set of numbers
     * @return: A list of lists
     */
    public List<List<Integer>> subsets(int[] nums) {
        // write your code here

        List<List<Integer>> resultList = new ArrayList<>();

        Integer[] arr = new Integer[nums.length];
        
        int index = 0;
        
        
        getsubsets(nums, arr, index, resultList);
        
        
        
        return resultList;
    }
    
    private void getsubsets(int[] nums, Integer[] arr, int index, List<List<Integer>> resultList) {
        if (index == arr.length) {
            List<Integer> list = new ArrayList<>();
            
            for (int i = 0; i<arr.length; i++) {
                if (arr[i] != null) {
                    list.add(arr[i]);
                }
            }
            
            Collections.sort(list);
            
            resultList.add(list);
            
            return;
        }
        
        arr[index] = null;
        getsubsets(nums, arr, index+1, resultList);


        arr[index] = nums[index];
        getsubsets(nums, arr, index+1, resultList);
    }
}
```