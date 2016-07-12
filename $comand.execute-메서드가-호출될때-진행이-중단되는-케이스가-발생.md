$comand.execute 메서드가 호출될때 stack에 쌓아놓은 후 실행,  
delay - liveUpdate 로직으로 인해 진행이 중단되는 케이스가 발생할 수 있음.  
이경우 process.execute 호출로 로직을 변경하거나, 
$command._useCallStackProcess = false; 플래그를 사용하여 회피한다.

다음은 $command 파일의 주석

             2016.07.04 : keris 노트 버그 주의 !!
             keris 노트에서 레거시 데이터 변환하여 보여주기 할때
             this._useCallStackProcess = false 상태에서 사용해야함
             process 도중에 $command.execute 가 여러번 실행되면
             (예:레거시 데이터 변환시 $propertyManager.sourceChange 에 의해 호출될때)
             $applications.freeze(); 된 상태가 지속되므로 liveupdate가 실행되지 않게되고 
             화면표시에 영향을 줌.
             이후 command 실행 대기상태로 들어가는 현상이 발생함
             (liveupdate 되지않고 따라서 값변화 없으므로 command 종료가 되지 않음)

             $command 파일에서 [_useCallStackProcess 간섭 구간] 부분을 사용하지 않아야함
             다음과 같이 _useCallStackProcess 기능을 잠시 비활성화 시켜 사용할것

                $command._useCallStackProcess = false;
                var process = $transProjectMacro.getProcess(param);
                $command.execute(process, function (result) {
                    $command._useCallStackProcess = true;
                }