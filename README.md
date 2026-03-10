# Array-9-gg
Practice program
class Solution:
    def leftView(self, root):
        if root is None:
            return []

        result = []
        q = deque()
        q.append(root)

        while q:
            n = len(q)

            for i in range(n):
                node = q.popleft()

                if i == 0:
                    result.append(node.data)

                if node.left:
                    q.append(node.left)
                if node.right:
                    q.append(node.right)

        return result
Output:
Input: 
root =
1 2 3 4 5 N N
Your Output:
[1, 2, 4]
Expected Output:
[1, 2, 4]


        
