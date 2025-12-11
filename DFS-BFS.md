# 개요
깊이 우선 탐색(DFS, Depth-First Search)
루트 노드(혹은 다른 임의의 노드)에서 시작해서 다음 분기(branch)로 넘어가기 전에 해당 분기를 완벽하게 탐색하는 방법
즉, 넓게(wide) 탐색하기 전에 깊게(deep) 탐색하는 것이다. 사용하는 경우: 모든 노드를 방문 하고자 하는 경우에 이 방법을 선택한다. 깊이 우선 탐색이 너비 우선 탐색보다 좀 더 간단하다.

너비 우선 탐색(BFS, Breadth-First Search)
루트 노드(혹은 다른 임의의 노드)에서 시작해서 인접한 노드를 먼저 탐색하는 방법
즉, 깊게(deep) 탐색하기 전에 넓게(wide) 탐색하는 것이다. 사용하는 경우: 두 노드 사이의 최단 경로 혹은 임의의 경로를 찾고 싶을 때 이 방법을 선택한다. Ex) 지구상에 존재하는 모든 친구 관계를 그래프로 표현한 후 Ash와 Vanessa 사이에 존재하는 경로를 찾는 경우 깊이 우선 탐색의 경우 - 모든 친구 관계를 다 살펴봐야 할지도 모른다. 너비 우선 탐색의 경우 - Ash와 가까운 관계부터 탐색

# 특징
기본적으로 그래프 탐색이기에, 어떠한 표현 방식으로 그래프를 탐색을 위한 구현을 하느냐, 그리고 그래프에 대한 기본 이해가 필요하다.
<img width="749" height="442" alt="image" src="https://github.com/user-attachments/assets/bcddb94a-ec4b-4c3d-8dc5-afd8b1a3daea" />
<img width="748" height="509" alt="image" src="https://github.com/user-attachments/assets/5a68cfd1-2936-49a8-86b7-c194d8e9f6ed" />
<img width="708" height="420" alt="image" src="https://github.com/user-attachments/assets/d36919f7-8394-4dd2-b9f9-4f121b0615d9" />
<img width="700" height="376" alt="image" src="https://github.com/user-attachments/assets/0297d5f3-108d-4543-97bf-068647d03abd" />
<img width="708" height="328" alt="image" src="https://github.com/user-attachments/assets/69f204ae-242b-4479-b042-526a69b998d8" />
<img width="713" height="401" alt="image" src="https://github.com/user-attachments/assets/e9069e1d-9463-461b-bd36-68240607ebd8" />

# 성능
<img width="758" height="364" alt="image" src="https://github.com/user-attachments/assets/7e49ea96-a0bf-4907-b2ce-4a53cccf343c" />

# Java 코드 예시
DFS   
`static void dfs ( int node) throws IOException {
            visited[node] = true;
            dfsList.add(node);
            for (int i = 1; i < graph.length; i++) {
                if (graph[node][i] != 0 && !visited[i]) {
                    dfs(i);
                }
            }
        }`
      
BFS
`static void bfs ( int node){
            Queue<Integer> queue = new ArrayDeque<>();
            queue.offer(node);
            visited[node] = true;
            while (!queue.isEmpty()) {
                int now = queue.poll();
                bfsList.add(now);
                for (int i = 1; i < graph.length; i++) {
                    if (graph[now][i] != 0 && !visited[i]) {
                        queue.offer(i);
                        visited[i] = true;
                    }
                }
            }
        }`


백준 1260 문제 풀이 코드   
        static int[][] graph;
        static int n;
        static boolean[] visited;
        static List<Integer> bfsList = new ArrayList<>();
        static List<Integer> dfsList = new ArrayList<>();

        static void dfs ( int node) throws IOException {
            visited[node] = true;
            dfsList.add(node);
            for (int i = 1; i < graph.length; i++) {
                if (graph[node][i] != 0 && !visited[i]) {
                    dfs(i);
                }
            }
        }

        static void dfs2 ( int node) throws IOException {
            Stack<Integer> stack = new Stack<>();
            stack.add(node);
            visited[node] = true;
            while (!stack.isEmpty()) {
                int now = stack.pop();
                dfsList.add(now);
                for (int i = graph.length - 1; i >= 0; i--) {
                    if (graph[now][i] != 0 && !visited[i]) {
                        stack.add(i);
                        visited[i] = true;
                    }
                }
            }
        }

        static void bfs ( int node){
            Queue<Integer> queue = new ArrayDeque<>();
            queue.offer(node);
            visited[node] = true;
            while (!queue.isEmpty()) {
                int now = queue.poll();
                bfsList.add(now);
                for (int i = 1; i < graph.length; i++) {
                    if (graph[now][i] != 0 && !visited[i]) {
                        queue.offer(i);
                        visited[i] = true;
                    }
                }
            }
        }

        public static void main (String[]args) throws IOException {
            BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
            BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));
            int[] input = Arrays.stream(br.readLine().split(" ")).mapToInt(Integer::parseInt).toArray();
            int n = input[0];
            int m = input[1];
            int v = input[2];
            graph = new int[n + 1][n + 1];
            visited = new boolean[n + 1];
            for (int i = 0; i < m; i++) {
                int[] nodes = Arrays.stream(br.readLine().split(" ")).mapToInt(Integer::parseInt).toArray();
                graph[nodes[0]][nodes[1]] = 1;
                graph[nodes[1]][nodes[0]] = 1;
            }
            dfs(v);
            visited = new boolean[n + 1];
            bfs(v);

            dfsList.forEach(x -> {
                try {
                    bw.write(Integer.toString(x) + " ");
                } catch (IOException e) {
                    throw new RuntimeException(e);
                }
            });
            bw.write("\n");
            bfsList.forEach(x -> {
                try {
                    bw.write(Integer.toString(x) + " ");
                } catch (IOException e) {
                    throw new RuntimeException(e);
                }
            });
            bw.flush();
            bw.close();
            br.close();


        }


