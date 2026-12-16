name=input("enter student name: ")
english=int(input("enter the marks in english: "))
maths=int(input("enter the marks in mathematics: "))
science=int(input("enter the marks in science: "))
total_marks=english+maths+science
avg=total_marks/3
print(name)
if english < 0 or english > 100 or maths < 0 or maths > 100 or science < 0 or science > 100:
    print("Invalid marks");
else:
    print("Total",total_marks)
    print("Average",round(avg,2))
    if(english>=35):
        print("English: pass");
    else:
        print("English:fail");
    if(maths>=35):
        print("Mathematics: pass");
    else:
        print("Mathematics:fail");
    if(science>=35):
        print("science: pass");
    else:
        print("science:fail");
