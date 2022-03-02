Welcome to the CRA22_7 wiki!

              interface
DBOperator <---------------------------->DB(MOC 대체 가능)


```C

enum class EInfoType {
    employeeNum,
    name,
    cl,
    phoneNum,
    birthday,
    certi,
}

typedef struct Employee {​
   int employeeNum;​
   string name;​
   string cl​;
   string phoneNum​;
   string birthday​;
   string certi​;
}​

<DB.h>
interface class DB {
public:
    virtual int add(Employee& employee) =0;
    virtual vector<Employee>& retrieve( enum Column, string tobe) = 0​; 
    virtual int delete(vector<int> employeeNums) = 0; // 삭제된 사원 수 반환. (음수 에러)​
    virtual Int Modify(vector<int> employeeNums, enum Column, string tobe) = 0;// 수정된 사원 수 반환(음수 에러)
}

<DBOperator.h>
class DBOperator {
public:
  DBOperator ();
  ~DBOperator ();
  bool ADD(Employee& employee);
  int DEL(EInfoType einfotype, string target);
  int SCH(EInfoType einfotype, string target);
  int MOD(EInfoType einfotype, string from, string to);
private:
  void print(vector<Employee> employee);
  bool isValidFormat();
  void parser();
  void loadInput();
private:
  ifstream input;
  vector<Employee> retrievedEmployee;
}
```